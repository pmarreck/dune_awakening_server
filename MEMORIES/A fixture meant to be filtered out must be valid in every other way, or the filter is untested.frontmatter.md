---
description: "A test fixture that the code should exclude must be otherwise valid, or a later step rejects it for another reason and the exclusion filter goes untested; prove it with a mutation that removes the filter."
datetime: 2026-12-01T18:45:30-05:00 # EST
tags: [memory, testing, fixtures, mutation-testing, negative-test, backup, jq]
---
In the backup listing order test (2026-11-18) the `.partial` backup fixture had an empty manifest `{}`. With the
`grep -v '\.partial$'` filter removed from `backups()`, the test still passed: `cmd_list` runs
`jq '... [.databases[].name]'` per backup, jq errored on the missing field, and the loop silently dropped the entry.
The filter only became tested once the fixture got a complete manifest; the same mutation then failed the test.

When a test asserts that something is excluded, build the excluded fixture exactly like an included one except for
the one property under test, and remove the filter once to watch the test fail.
