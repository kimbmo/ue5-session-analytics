# Contributing to Session Analytics

Contributions that improve the reusable UE5 plugin are welcome: bug reports, reproducible examples, documentation, compatibility fixes and tests.

## Development

1. Fork and clone the repository.
2. Open `SessionAnalyticsDemo.uproject` in Unreal Engine 5.8. The plugin and analytics demo are also documented as compatible with UE 5.7; the escape-room assets require 5.8.
3. Build the Editor target and run the AnalyticsDemo map.
4. Run the existing automation tests (Session Frontend > Automation, filter SessionAnalytics), or:
   ```
   UnrealEditor-Cmd <Project>.uproject -ExecCmds="Automation RunTests SessionAnalytics; Quit" -unattended -nullrhi
   ```

## Pull requests

- Keep changes focused and explain the problem, solution and compatibility impact.
- Include a reproduction or regression test for behavior changes.
- Preserve the existing CSV format and Blueprint API unless a breaking change is explicitly documented.
- Report the engine version, platform and test results; distinguish tests actually run from those not run.
- Do not submit private logs, credentials, proprietary assets or code you do not have permission to contribute.
- Licensing of contributions must be clarified with the maintainer before submitting code.

## Issues

Use the bug report or feature request template. For a potential security issue, avoid posting sensitive details publicly; contact the maintainer privately if a private reporting channel is available.

The maintainer reviews contributions as availability permits; there is no guaranteed response time.
