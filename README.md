<p align="center">
  <img src="assets/banner.svg" alt="Ransomware Incident Response Tabletop Scorer banner" width="1280">
</p>

<h1 align="center">Ransomware Incident Response Tabletop Scorer</h1>

<p align="center"><strong>Score declared ransomware tabletop exercises for decision coverage: isolation, legal, communications, ransom decision, recovery order and lessons learned. Dependency-free Python CLI.</strong></p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-green.svg" alt="License: MIT"></a>
  <img src="https://img.shields.io/badge/python-3.10%2B-blue.svg" alt="Python 3.10 or newer">
  <img src="https://img.shields.io/badge/dependencies-none-brightgreen.svg" alt="No dependencies">
</p>

## Why this exists

Rehearse the ransom note before it arrives. This tool turns a declared tabletop exercise posture into a scored,
ranked fix list a reviewer can gate in CI, instead of a spreadsheet nobody
re-reads. Domain: incident response.

> Only assess systems you own or have permission to assess. This tool only
> reads a JSON file you declare: it never connects to a live system, probes
> a host, or touches the network, and has no network code at all. All
> shipped samples are synthetic.

## Quick start

```bash
python3 ransomware_incident_response_tabletop_scorer.py examples/sample-hardened.json
python3 ransomware_incident_response_tabletop_scorer.py examples/sample-exposed.json --format json
python3 ransomware_incident_response_tabletop_scorer.py examples/sample-critical.json --format csv --output report.csv
python3 ransomware_incident_response_tabletop_scorer.py examples/sample-exposed.json --fail-below 75
```

Exit codes: 0 on success, 1 when `--fail-below` trips, 2 on usage, file or
validation errors. Expected outputs for every sample are shipped beside the
inputs in `examples/` as `-output.txt`, `-output.json` and `-output.csv`.

## Input format

```json
{
  "organization": "Example Organization",
  "exercises": [
    {"id": "tabletop-exercise-1", "criticality": "critical",
     "isolation_decision_rehearsed": true, "ransom_decision_policy": false}
  ]
}
```

Each tabletop exercise declares the controls below as true/false (missing counts
as false). `criticality` is one of critical, high, medium, low and weights
that item in the overall score.

## Checks

| Key | Severity | Weight | Finding when absent |
|---|---|---:|---|
| `isolation_decision_rehearsed` | critical | 18 | Isolation decision not rehearsed |
| `ransom_decision_policy` | critical | 16 | No ransom decision policy |
| `executive_participation` | high | 14 | Executives did not participate |
| `communications_plan_tested` | high | 14 | Communications plan not tested |
| `recovery_order_defined` | high | 12 | Recovery order not defined |
| `backup_restore_included` | medium | 10 | Backup restore not part of exercise |
| `law_enforcement_route` | medium | 8 | Law-enforcement route unknown |
| `lessons_tracked_to_closure` | low | 8 | Lessons not tracked to closure |

## Scoring

Per item: earned weight / 100. Overall: criticality-weighted average.
Grades A (90+) to F (below 40); verdicts HARDENED, SUPERVISED, EXPOSED,
UNGUARDED, CRITICAL. See `docs/scoring.md`.

## Tests

```bash
python3 -m unittest discover -s tests
```

## Author

Sajid Hussain Raza, Co-founder and Director, Cyber Legends, Lahore.
https://cyberlegends.org

## License

MIT. See `LICENSE`.
