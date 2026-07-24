# Provenance

This repository is a **direct snapshot download**, not a fork or a live mirror, from:

https://www.cms.gov/pc-pricerarchive

specifically:

- File: `fy20222-ipf-pricer-software-updated-112321.zip`
- URL: https://www.cms.gov/files/zip/fy20222-ipf-pricer-software-updated-112321.zip
- Downloaded: 2026-07-24

## What this is

The **Inpatient Psychiatric Facility (IPF) Prospective Payment System (PPS)
Pricer** — one of CMS's ~10 "Pricer" mainframe COBOL applications, used by
the Medicare shared systems to calculate IPF claim payments. This zip is
itself a cumulative archive across three point-releases within FY2022; per
the newest release's own `IPF-FY22.2-readme.txt`:

```
DATASET NAME:        MU00.@BFN2699.IPNDM222
PRICER:              INPATIENT PSYCH PAYMENT SYSTEM (IPF)
VERSION:             2022.2
IMPLEMENTATION DATE: 10/01/2021
BETA/PRODUCTION:     PRODUCTION
RELEASE DATE:        10/28/2021
```

**Version 2022.2, Production** (superseding the 2022.0 and 2022.1 point
releases also present in this zip). This is the last COBOL release of the
IPF Pricer: CMS converted all Pricer applications to Java starting in
2021-2022 and stopped posting COBOL source entirely after that. There will
be no newer COBOL version of this system — this snapshot is not going to
become stale relative to some future release.

## Why a plain snapshot instead of anything fancier

There's no upstream git repository to fork — CMS distributes this as a zip on
a web page. This repo exists purely as a **test/eval corpus**: real-world
COBOL for benchmarking code-intelligence tooling. Not tied to any one
consumer; any tool needing a labeled COBOL corpus can use it.

## License / redistribution

This is a work of the U.S. Government (Centers for Medicare & Medicaid
Services) and, as such, is generally not subject to copyright protection in
the United States (17 U.S.C. §105). This is not legal advice — it's the
general rule for U.S. federal government works, noted here for context, not
asserted as a definitive legal conclusion.

## Updating

There's nothing to track or merge — CMS will never publish a newer COBOL
version of this Pricer. If a mistake is found in this snapshot, re-download
fresh from the URL above and replace this repo's contents wholesale.
