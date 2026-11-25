1. Support warm sessions in Windows.
2. Speed up tests that depend on WebGL by sharing work with the GPU.
3. Run only affected tests with `--only-changed`.
4. Option to keep dev servers running between runs.
5. Option to skip timer waits. Fast-forward debounces, polling and retries while a test only waits.
6. Tools to help users identify flaky tests.
7. Network throttling 
8. Race finder. Delay and reorder API responses one at a time, then replay what broke:
9. Recommended agent skills.
10. Page diffs for agents in MCP snapshots, today we only have `full` or `none`.
11. Support touch gestures
12. Support zoom
13. Clipboard helpers
14. Option to share app asset cache instead of clearing HTTP cache between tests forcing each test to download the whole app
15. Group failures by cause. When 40 tests fail because login is down, agent mode prints all 40. Print the cause once, with the list of affected tests.

Note: We might not be able to implement all these things since many of them are just untested ideas.