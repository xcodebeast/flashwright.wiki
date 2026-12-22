- Support warm sessions in Windows.
- Option to skip timer waits. Fast-forward debounces, polling and retries while a test only waits.
- Tools to help users identify flaky tests.
- Race finder. Delay and reorder API responses one at a time, then replay what broke:
- Recommended agent skills.
- Page diffs for agents in MCP snapshots, today we only have `full` or `none`.
- Support touch gestures
- Support zoom
- Clipboard helpers
- Near-miss warnings. Flag tests that passed but almost didn't: an assertion that needed 4.8 of its 5 seconds or a click before the page was ready.

Note: We might not be able to implement all these things since many of them are just untested ideas.