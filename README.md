# reserved-coverage

> The on-demand spend you forgot to commit.

**Status:** 🚧 In development

## Overview

Report reserved instance, savings plan and committed-use coverage gaps with the on-demand spend that is not covered, per service and per region.

## Features

- Pulls coverage and utilization from AWS Cost Explorer, Azure Reservations and GCP committed-use discounts through one interface
- Splits every service and region into covered, uncovered and over-committed, with the dollar figure attached to each
- Flags reservations expiring inside a configurable window before they lapse into on-demand
- Reports utilization below target, so unused commitments show up next to the uncovered spend
- Baselines uncovered usage over a lookback period, so a one-week spike is not sold as a commitment
- Markdown and JSON output suitable for a monthly FinOps review

## Stack

Python + boto3, google-cloud-billing, azure-mgmt-consumption, click and pandas.

## Usage

```bash
reserved-coverage --provider aws --lookback 90d --min-uncovered 500 \
  --expiring-within 60d --format markdown
```

## License

MIT
