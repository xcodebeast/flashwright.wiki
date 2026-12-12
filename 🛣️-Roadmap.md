- Support warm sessions in Windows.
- Run only affected tests with `--only-changed`.
- Option to keep dev servers running between runs.
- Option to skip timer waits. Fast-forward debounces, polling and retries while a test only waits.
- Tools to help users identify flaky tests.
- Network throttling
- Race finder. Delay and reorder API responses one at a time, then replay what broke:
- Recommended agent skills.
- Page diffs for agents in MCP snapshots, today we only have `full` or `none`.
- Support touch gestures
- Support zoom
- Clipboard helpers
- Option to share app asset cache instead of clearing HTTP cache between tests forcing each test to download the whole app
- Group failures by cause. When 40 tests fail because login is down, agent mode prints all 40. Print the cause once, with the list of affected tests.
- Near-miss warnings. Flag tests that passed but almost didn't: an assertion that needed 4.8 of its 5 seconds or a click before the page was ready.

Note: We might not be able to implement all these things since many of them are just untested ideas.