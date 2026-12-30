# Kraken Security

**Personal C++ project · Windows · Early prototype**

Can a short login history tell me which sign-ins need a closer look? I’m building a C++ console application to explore that question using simulated login records.

## What works today

I can now import simulated login records from a text file, run a scan from the console menu and review the alerts. The detector flags an IP address when it reaches 10 failed logins in a rolling 60-second window.

The tricky part was keeping one alert per IP without missing a rise in severity. In one test I simulated a failed login every second for 55 seconds. The same alert went from Medium to High to Critical. The final result was **55 failures and one alert**.

## Recent manual checks

| Test | What I saw |
| --- | --- |
| Three IPs with 10, 15 and 5 failures | Two alerts. The third IP stayed below the threshold. |
| Three IPs with 10, 25 and 55 failures | One Medium, one High and one Critical alert. |
| Import a file with 12 simulated logins | Two successes, ten failures and one Medium alert. |

These checks use fictional data. An alert highlights activity to investigate. The prototype doesn’t monitor live accounts or block sign-ins.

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

**30 December 2026** — Tested the interactive menu, file import and automatic severity updates.

**29 December 2026** — Added detection by IP address and tested the failure threshold, timing boundaries and successful logins.

**28 December 2026** — Started modelling login events and collecting them in a C++ console prototype.

## Roadmap

| Next feature | How I’ll check it |
| --- | --- |
| Repeat imports | Load the same file twice and check that the totals stay the same. |
| Report export | Compare a saved report with the alerts on screen. |
| Account summaries | Keep counts separate when different accounts sign in between attempts. |
| Input validation | Check empty and malformed records and explain rejected input. |
| Import exported login logs | Compare the results with a reviewed, anonymised sample. |

## Availability

This repository contains public project notes. The source code is private. No executable or commercial release is available yet.
