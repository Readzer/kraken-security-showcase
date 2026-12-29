# Kraken Security

**Personal C++ project · Windows · Early prototype**

Can a short login history tell me which sign-ins need a closer look? I’m building a C++ console application to explore that question using simulated login records.

## What works today

Kraken Security displays login attempts, counts failures and flags possible brute-force activity. It raises an alert when **10 or more logins fail from the same IP address in a rolling 60-second window**.

For example, 10 failures from one IP over 45 seconds trigger an alert. Split those same failures between two IPs, nine from one and one from the other, and neither triggers it. The total stays the same in both cases.

An alert gives me a pattern to investigate. It can’t tell me why the logins failed. The prototype currently stops after the first alert and works with simulated data only.

## Manual tests · 29 December 2026

I ran six scenarios and checked the console output against the expected result. **All six passed.**

| Simulated activity | Alert observed | Result |
| --- | --- | --- |
| 10 failures from one IP over 45 seconds | Yes | Passed |
| 9 failures from one IP | No | Passed |
| 10 failures from one IP over 59 seconds | Yes | Passed |
| 10 failures from one IP over exactly 60 seconds | No | Passed |
| 9 failures from one IP and 1 from another | No | Passed |
| 12 successful logins | No | Passed |

The one-second difference matters. At 59 seconds the first failure still counts. At exactly 60 seconds it has dropped out of the window.

## Development log

**29 December 2026** — Added detection by IP address and tested the failure threshold, timing boundaries and successful logins.

**28 December 2026** — Started modelling login events and collecting them in a C++ console prototype.

## Roadmap

| Next feature | How I’ll check it |
| --- | --- |
| Multiple suspicious IPs | Flag each qualifying address once in the same run. |
| Alert management | Review alerts together with the time and source of each one. |
| Account summaries | Keep counts separate when different accounts sign in between attempts. |
| Input validation | Check empty and malformed records and explain rejected input. |
| Import exported login logs | Compare the results with a reviewed, anonymised sample. |

## Availability

This repository contains public project notes. The source code is private. No executable or commercial release is available yet.

