# Natural-Language EV Charging Request Dataset

This directory releases the 900-sample natural-language-to-JSON dataset used in:

> *Semantic Dispatch of Electric Vehicle Virtual Power Plants: Two-Stage Fine-Tuning of Lightweight LLMs With Operational Consequence Feedback*

## Files

| File | Description | Samples |
| :--- | :--- | :---: |
| `train_600.json` | Training split (200 `CreateRequest`, 200 `UpdateRequest`, 200 `CancelRequest`) | 600 |
| `test_300.json` | Test split (100 `CreateRequest`, 100 `UpdateRequest`, 100 `CancelRequest`) | 300 |
| `errata.json` | Transparent record of three known departure-time label errata identified during physical-dispatch reference auditing | 3 |

## Data Construction

- **Underlying charging parameters**: Derived from public EV charging station session records of the City of Palo Alto.
- **Natural-language generation**: A cloud-side LLM (`Qwen3-Max`) rewrites structured EV charging records into diverse colloquial user expressions using event-specific system prompts (excerpts are provided in Section VI, Fig. S1 of `supplementary_material.pdf`). The prompts instruct the model to vary wording, expression style, and parameter order.
- **Cross-set verification**: There are no identical normalized request texts between `train_600.json` and `test_300.json`, and no identical combinations of supplied demand parameters for `CreateRequest` or `UpdateRequest` across the two splits (even after excluding `EV ID`). Two `CancelRequest` labels share the same `EV ID` across the splits with distinct request texts.

## Schema

Each record in `train_600.json` and `test_300.json` has the following fields:

```json
{
  "index": 2,
  "split": "train",
  "event_type": "CreateRequest",
  "user_request": "Hey there! Just wanted to drop a quick note about my charging plan for tomorrow...",
  "target_json": {
    "RequestType": "CreateRequest",
    "EV ID": "236",
    "Arrival Time": "Day1_11:30",
    "Expected Departure Time": "Day1_13:45",
    "Target Energy (kWh)": 5.26,
    "Max Power (kW)": 6.62,
    "V2G Allowed": 0
  }
}
```

- `CreateRequest`: Specifies `RequestType`, `EV ID`, `Arrival Time`, `Expected Departure Time`, `Target Energy (kWh)`, `Max Power (kW)`, and `V2G Allowed` (`0` or `1`).
- `UpdateRequest`: Specifies `RequestType`, `EV ID`, and only the user-revised subset of demand parameters.
- `CancelRequest`: Specifies `RequestType` and `EV ID`.

## Label Errata Note

`train_600.json` and `test_300.json` preserve the exact original labels used for all semantic parsing benchmarks reported in the paper so that published accuracy figures remain directly reproducible. Three samples (`train[69]`, `train[220]`, and `test[146]`) with a departure-time label discrepancy discovered during physical-reference auditing are transparently documented in `errata.json`.

## License

This dataset is released under the [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/) license.
