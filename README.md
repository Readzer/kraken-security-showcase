# Kraken Security

**Personal C++ project · Windows · Early prototype**

Can a short login history tell me which account needs a closer look? I’m building a console application to explore that question, starting with simulated sign-ins.

## What the first version should show

A total tells me how many sign-ins failed. The sequence shows whether those failures cluster around one account, even when other people sign in successfully between attempts.

| Time | Fictional account | Result |
| --- | --- | --- |
| 09:00 | demo-a | Success |
| 09:01 | demo-b | Failed |
| 09:02 | demo-b | Failed |
| 09:03 | demo-c | Success |
| 09:04 | demo-b | Failed |

**Expected result:** 5 events, 2 successes and 3 failures. All three failures involve demo-b. I would investigate that pattern before drawing a conclusion about its cause.

This is a worked example. A verified application screenshot will follow once the prototype builds and passes the test.

## Development log

**28 December 2026** — Started modelling login events and collecting them in a C++ console prototype. The next milestone is a reproducible build with a checked failure count.

## Roadmap

| Target | How I’ll check it |
| --- | --- |
| v0.1 · Event display and totals | Run the example above and compare every row and the total. |
| v0.2 · Account summaries | Check that interleaved accounts keep separate counts. |
| v0.3 · Input validation | Test empty and malformed records and explain rejected input. |

## Availability

This repository contains public project notes. The source code is private. No executable or commercial release is available yet.
