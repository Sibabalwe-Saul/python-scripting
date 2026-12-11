# Python Security Log Analyser

I built this project to practise Python and explore how login records can be used in basic cybersecurity monitoring.

The script reads a CSV file containing login events, counts successful and failed logins, and identifies IP addresses with repeated failed attempts. It then saves detected alerts to a CSV report.

## What I used
- Python
- CSV files
- Python built-in libraries (`csv`, `argparse`, `collections`, `datetime` and `pathlib`)
- `unittest` for testing

## Running the project

Open the project folder in VS Code and run:

```bash
python security_analyser.py
```

The application reads `data/sample_logs.csv` and saves its results in `reports/security_alerts.csv`.

You can also change the failed-login threshold:

```bash
python security_analyser.py --threshold 3
```

## Sample results

The sample data contains 12 login events, including six failed attempts from one IP address.

The application identifies this activity as possible brute-force behaviour.

The records are simulated and are only being used for testing.

## Power BI

I also want to use this project to practise working with CSV data in Power BI.

I plan to create visuals showing:
- Total login attempts.
- Successful versus failed logins.
- Failed attempts by source IP address.
- Detected security alerts.

I will add screenshots of my Power BI work here.

## What I learned

This project helped me practise Python functions, reading CSV files, working with dictionaries and counters, handling file paths and testing code.

One thing I would like to improve is detecting repeated failed logins within a specific time window rather than counting all failures in a file.
