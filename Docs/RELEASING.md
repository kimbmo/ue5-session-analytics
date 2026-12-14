# Release checklist

This is a proposed maintainer workflow, not a record of published releases.

1. Confirm redistribution rights and the license for all files included in the plugin package.
2. Review changes to the plugin and update Version/VersionName in SessionAnalytics.uplugin as appropriate.
3. Build the plugin on each engine version claimed to be supported. Run SessionAnalytics automation tests and the AnalyticsDemo map, and inspect the CSV.
4. Record actual results in the release notes. Do not claim untested engine versions or platforms.
5. Package only Plugins/SessionAnalytics (descriptor, source, required resources, documentation and license). Exclude generated Binaries, Intermediate, Saved, project-specific content and raw player logs unless explicitly required and cleared for distribution.
6. Optionally use Unreal Automation Tool:
   ```
   RunUAT.bat BuildPlugin -Plugin="<repo>/Plugins/SessionAnalytics/SessionAnalytics.uplugin" -Package="<output>/SessionAnalytics" -TargetPlatforms=Win64
   ```
7. Test the resulting package in a clean UE project; verify the installation instructions.
8. Publish a GitHub release with the tested version, compatibility matrix, changelog, known limitations and downloadable package. Tag the tested commit.

## Suggested release notes structure

- Version and release date
- Added / Changed / Fixed
- Verified engine versions and platforms
- Installation instructions and known limitations
- Test results
