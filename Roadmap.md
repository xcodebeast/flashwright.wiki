0. Support warm sessions in Windows.
1. Speed up tests that depend on WebGL by sharing work with the GPU.
2. Run only affected tests with `--only-changed`.
3. Option to keep dev servers running between runs.
4. Option to skip timer waits. Fast-forward debounces, polling and retries while a test only waits.
5. Tools to help users identify flaky tests.
6. Network throttling 
7. Recommended agent skills.
8. Page diffs for agents in MCP snapshots, today we only have `full` or `none`.
9. Support touch gestures
10. Support zoom
11. Clipboard helpers
12. Option to share app asset cache instead of clearing HTTP cache between tests forcing each test to download the whole app again.

Note: We might not be able to implement all these things since many of them are just untested ideas.