# Lab Guide

1. Copy `examples/sample-exposed.json` and replace the synthetic values with your declared tabletop exercise posture.
2. Run `python3 ransomware_incident_response_tabletop_scorer.py your-file.json` and read findings most severe first.
3. Fix critical and high findings, re-run, and gate CI with `--fail-below 75`.
4. Verify every declaration against the live system; this tool audits declarations, not reality.
