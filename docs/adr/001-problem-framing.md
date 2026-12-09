# ADR 001: Problem framing

- **Status:** Proposed
- **Date:** 2026-12-09
- **Deciders:** Victor Koko

## Context

Businesses that take bookings lose money when a reserved slot goes unused: the room, chair or shift was held for someone who didn't come, and it's usually too late to give it to anyone else. If the business knew in advance which bookings were at risk, it could act: send a reminder, ask for a deposit, confirm by phone, or carefully overbook.

This project builds a model that flags at-risk bookings early enough to act on them. Before writing code we need to fix five things: which domain to start with, what exactly counts as a positive case, when the prediction is made, what a wrong prediction costs, and how we'll judge success.

### Data available

The first domain is hotels, using the public **Hotel Booking Demand** dataset (Antonio, Almeida & Nunes, 2019, *Data in Brief*). It contains about 119,000 bookings for two hotels in Portugal (one resort, one city hotel), with arrival dates from July 2015 to August 2017. Details go in the [datasheet](../datasheet.md).

Each booking ends in one of three states (`reservation_status`), and the date of that state is recorded (`reservation_status_date`):

| Status      | Meaning                          | Approx. share |
|-------------|----------------------------------|---------------|
| `Check-Out` | Guest arrived and stayed         | ~63%          |
| `Canceled`  | Booking cancelled before arrival | ~36%          |
| `No-Show`   | Guest never arrived or cancelled | ~1%           |

These shares are approximate and will be confirmed during exploration.

## Decision

### 1. Domain

Start with **hotels only**. Salon and staffing come later, through their own configs, once the pipeline works end to end on one domain. The code reads domain-specific settings (column names, horizon, costs) from `configs/<domain>.yaml`, so adding a domain shouldn't mean changing code.

### 2. Prediction point

The model scores a booking **7 days before its arrival date** (`horizon_days: 7` in `configs/hotel.yaml`).

- That gives the hotel time to act: send a reminder, take a deposit or release the room.
- It's late enough that most of the booking's history is known.
- Only bookings **still active at that point** are scored. A booking cancelled 30 days out is no longer a risk to manage at 7 days.

### 3. Target

For a booking that is still active 7 days before arrival:

> **`target = 1`** if the guest does not arrive, meaning the booking is cancelled within the last 7 days or ends as a no-show.
> **`target = 0`** if the guest checks in.

This combines late cancellations and no-shows. From the hotel's side they cause the same problem: a room held until it's too late to resell. Predicting true no-shows alone (~1% of bookings) would leave too few positive cases to learn from or to evaluate reliably.

The label is built from `reservation_status` and `reservation_status_date`. Neither column may ever be used as a feature.

### 4. Features: no leakage

A feature is allowed only if its value would have been known at the prediction point (arrival minus 7 days). In practice:

- **Allowed:** lead time, arrival date parts, length of stay, party size, market segment, distribution channel, deposit type, customer type, repeat-guest flag, past cancellations, special requests made at booking.
- **Excluded:** `reservation_status`, `reservation_status_date`, `is_canceled` (all describe the outcome).
- **Needs checking during exploration:** `assigned_room_type`, `booking_changes`, `days_in_waiting_list`, `adr`. The dataset may record these as of the final status rather than at the prediction point. Each gets a decision in the datasheet before it is used.

### 5. Costs and decision rule

The model outputs a calibrated probability. A separate threshold turns it into an action. The threshold is chosen to minimise expected cost, not fixed at 0.5.

Starting assumptions (placeholders, set in config and revisited):

| Outcome                                      | Cost   |
|----------------------------------------------|--------|
| Missed at-risk booking (false negative)      | 1 room-night of revenue (`adr` × nights, capped) |
| Unneeded action on a good guest (false positive) | Small fixed cost: one reminder or a deposit request that may annoy the guest |
| Correctly flagged at-risk booking            | Action cost minus the share of revenue recovered |

Because a missed booking costs far more than a reminder, the threshold is expected to be well below 0.5.

### 6. Success criteria

Evaluated on a **held-out later time period** (see [ADR 002](002-time-split.md)), never a random split:

- **Primary metric: PR-AUC.** Positives are the minority class, so ROC-AUC would look better than the model really is.
- **Calibration: Brier score** and a reliability plot. The probabilities feed a cost calculation, so they need to be accurate as probabilities, not only in the right order.
- **Business metric: expected cost saved** at the chosen threshold, compared with doing nothing and with flagging every booking.
- **Must beat the baselines:**
  1. Predicting the training-period positive rate for every booking.
  2. A simple rule on lead time and deposit type.

A model that doesn't clearly beat baseline 2 isn't worth deploying.

## Alternatives considered

- **Predict cancellation at booking time (`is_canceled`).** This is the most common framing of this dataset. Rejected: it mixes cancellations made months ahead, which cost the hotel little, with last-minute ones, which are expensive. It also scores bookings at a point where there's little time to act on the cancellation anyway.
- **Predict true no-shows only.** Closest to the project's name, but with ~1% positives the model would have too little signal and the evaluation would be unstable.
- **Score at several horizons (30, 14, 7, 1 days).** More realistic, but more complex to build and evaluate. Deferred: the pipeline takes the horizon from config, so this can be added later.
- **Start with salon data.** No suitable public dataset was found; synthetic data first would make results hard to trust. Deferred.

## Consequences

- **Positive:** the target matches a decision the business can actually make, the cost-based threshold ties model quality to money, and the config-driven design leaves room for other domains.
- **Negative:** building the label needs extra preparation (filtering to bookings active at the horizon, then labelling from status dates) instead of using `is_canceled` directly. This logic needs its own tests.
- **Risk:** some columns may contain information from after the prediction point. Every feature must be checked before it is used.
- **Risk:** the data covers 2015–2017 and two hotels. Results may not carry over to other hotels or to booking behaviour after 2020. This limitation goes in the model card.
- **Follow-ups:** ADR 002 (time-based split), the datasheet (data source, columns and leakage checks), and `configs/hotel.yaml` (`horizon_days`, cost values).
