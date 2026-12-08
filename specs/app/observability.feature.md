# Observability

The app keeps a log of its own work: sync ticks, git commands, document saves, plugin and agent events. It is written to `~/.specdriven/logs/specdriven.log`, and the Observability page reads it back (Logs), sets how much is written (Verbosity) and shows memory and disk beside it (resource-usage.feature.md). A log that says what happened but not how long it took cannot answer "why is this slow?". The durations used to exist only as OpenTelemetry spans, which go nowhere unless a collector is configured, so the log carries them itself.

- Durations are whole milliseconds, in attributes whose names end in `_ms`. Searching the Logs tab for `_ms`, or picking a component (`open`, `perf`, `reload`, `git`), finds them.
- Nothing here needs a collector, and nothing changes what a collector receives.

## S1: A slow step is logged with how long it took @v1 [proposed]

- Given: the app doing a step it traces, such as a drift pass over the folder, a document save or a migration
- When: the step takes 100 ms or longer
- Then: the log gets one `[perf]` line naming the step, with `duration_ms` and the step's own figures (the folder, how many files it imported or absorbed)
- and a step that fails is timed the same way
- and a quicker step leaves no line, so the log is not filled with them; `SPECDRIVEN_SLOW_SPAN_MS` changes the 100 ms, and 0 logs every step

[test: a span that ran long leaves a line with its duration and attributes : https://github.com/SpecDriven/specdriven-app/blob/main/tests/telemetry.test.ts#L333 ]
[test: a span that was quick leaves none, and neither does a quiet one : https://github.com/SpecDriven/specdriven-app/blob/main/tests/telemetry.test.ts#L346 ]
[test: a span that fails is timed all the same : https://github.com/SpecDriven/specdriven-app/blob/main/tests/telemetry.test.ts#L354 ]
[test: a document store step that ran long is logged too : https://github.com/SpecDriven/specdriven-app/blob/main/tests/telemetry.test.ts#L364 ]

## S2: A sync tick is logged with where its time went @v1 [proposed]

- Given: a data folder the app syncs on its timer
- When: a sync tick ends
- Then: the log gets one `[reload] tick` line with the time each part took (waiting for its turn, the pull, the preparations, the drift pass, the notebook, the plugins' passes, the commit and push) and the total
- and the line says how many documents the tick loaded and how many files it skipped as unchanged (automerge-store.feature.md "A sync tick loads only the documents that changed")
- and each git step's own line (the pull, the push, the write-access check, the commit of saved changes) says how long it took, slow or not

[test: a sync tick's line says where its time went : https://github.com/SpecDriven/specdriven-app/blob/main/tests/telemetry.test.ts#L381 ]

## S3: Opening a folder is logged with how long it took @v1 [proposed]

- Given: the app starting on a data folder, or a window opening one
- When: the folder's first sync ends
- Then: the log gets an `[open] folder synced` line with the folder, whether it was the app's start or a window opened later, how long it took until the folder could be read, and how long the whole sync took
- and the first read of the folder is logged once, with how long it waited for that sync and whether the wait ran into its limit
- and the page's first settings read is logged with its duration and how much of it was mounting the folder's plugins
- and when its first screen is up, the page tells the server how long its own start took (the settings read, the feature list with the readme, the plugins' bundles, and all of it), which is logged as `[open] page ready`; the server keeps numbers only
- and the GitHub CLI's account and hosts, which the settings read reports and the CLI answers over the network, are asked for together as the app starts, so the page's first read does not wait for them one after the other
- Otherwise: the demo and the read-only site, whose pages report nothing

[test: opening a folder is logged with its sync and how long the first read waited : https://github.com/SpecDriven/specdriven-app/blob/main/tests/appStartSync.test.ts#L161 ]
[test: POST /api/logs/open writes the page's timings as one line, numbers only : https://github.com/SpecDriven/specdriven-app/blob/main/tests/logs.test.ts#L233 ]
[test: posts the phases in whole milliseconds : https://github.com/SpecDriven/specdriven-app/blob/main/tests/bootStateRetry.test.ts#L96 ]
[test: a server that cannot be told is nobody's concern : https://github.com/SpecDriven/specdriven-app/blob/main/tests/bootStateRetry.test.ts#L117 ]
[test: the GitHub CLI is asked for its account and hosts as the app starts, not by the page : https://github.com/SpecDriven/specdriven-app/blob/main/tests/appStartSync.test.ts#L208 ]
