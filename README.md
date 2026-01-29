# CC Lab – Monolithic Application Performance Analysis

**SRN:** PES1UG23CS113

## Description
This project demonstrates the limitations of a monolithic architecture using a fest registration system built with FastAPI and SQLite.

The lab includes:
- Intentional crash demonstration
- Performance bottleneck analysis
- Load testing using Locust
- Code optimization and comparison

## Routes Tested
- /checkout
- /events
- /my-events

## Tools Used
- FastAPI
- SQLite
- Locust
- Python

## Observations
- A single bug crashes the entire monolith
- Inefficient loops drastically increase response time
- Optimizing logic improves performance but architecture remains monolithic

## How to Run
```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
uvicorn main:app --reload
