---
# inkscape-cloud-architect-1bbl
title: ica setup installs AWS-Resource-databases-light.svg but render expects database-light
status: todo
type: bug
created_at: 2026-11-26T08:41:04Z
updated_at: 2026-11-26T08:41:04Z
---

With the AWS asset pack of 04-30-2026, `ica setup` installs `AWS-Resource-databases-light.svg` (plural). `ica render` and `ica doctor` look for `AWS-Resource-database-light.svg` (singular), the name the specs use for RDS, ElastiCache and DynamoDB icons.

Result: `ica doctor` reports the symbol missing after a fresh `ica setup`. `ica render` fails on every account that has a database, with:

    AttributeError: 'NoneType' object has no attribute 'bounding_box'

raised from a `<use>` whose href resolves to nothing.

## Expected

- `ica setup` and `ica render` agree on the file name, or render accepts both names.
- A missing symbol gives a clear error naming the symbol, not an AttributeError.

## Workaround

    ln -s AWS-Resource-databases-light.svg ~/.config/inkscape/symbols/aws-architect/AWS-Resource-database-light.svg
