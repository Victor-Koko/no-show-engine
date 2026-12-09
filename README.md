# No-Show Engine

Predicts which bookings are likely to be no-shows, so businesses can act early: send a reminder, ask for a deposit, or overbook carefully.

The same pipeline is configured for several domains (hotels, salons, staffing) through YAML files in [`configs/`](configs/).

> **Status:** early development. The structure and docs are in place; the data pipeline and models are in progress.

## The problem

A missed booking costs money and capacity, and it's usually discovered too late to fill the slot. This project estimates, for each upcoming booking, the probability that the customer won't turn up. It then turns that probability into a decision using a threshold chosen to balance the cost of a wasted slot against the cost of bothering a customer who would have come anyway.

How the problem is framed, and why, is recorded in [ADR 001](docs/adr/001-problem-framing.md).

## Approach

1. **Collect and validate** booking data, with schema and quality checks before anything is trained.
2. **Split by time, not at random**: the model trains on the past and is tested on the future, which is how it's used in practice ([ADR 002](docs/adr/002-time-split.md)).
3. **Engineer features** such as lead time, booking history and day/time.
4. **Train and tune** a classifier.
5. **Calibrate** the probabilities so a predicted 30% really means about 30%.
6. **Choose a threshold** from business costs rather than defaulting to 0.5.
7. **Serve** predictions through a FastAPI app.
8. **Monitor** drift and performance after deployment.

## Results

_To be added once the first model is evaluated on the held-out time period._

## Getting started

Requires Python 3.12+ and [uv](https://docs.astral.sh/uv/).

```bash
git clone https://github.com/Victor-Koko/no-show-engine.git
cd no-show-engine
uv sync
```

Data is versioned with [DVC](https://dvc.org/) and isn't stored in Git.

## Project structure

```
no-show-engine/
├── configs/             # per-domain settings (hotel, salon, staffing)
├── data/                # tracked by DVC, never committed to Git
├── docs/
│   ├── adr/             # architecture decision records
│   ├── datasheet.md     # what the data is and where it comes from
│   ├── model_card.md    # what the model does, its limits and risks
│   └── non_technical_summary.md
├── notebooks/           # exploration only, not imported by code
├── src/no_show_engine/
│   ├── data/            # collect, validate, split
│   ├── features/
│   ├── models/          # train, tune, calibrate, threshold
│   ├── serving/         # FastAPI app
│   └── monitoring/
├── tests/               # unit, data, model, api
└── Dockerfile
```

## Documentation

- [Non-technical summary](docs/non_technical_summary.md): the project in plain language
- [Datasheet](docs/datasheet.md): the data
- [Model card](docs/model_card.md): the model, how it was evaluated, and its limitations
- [Architecture decision records](docs/adr/): key design choices and the reasons for them
