The following guide will include version names to illustrate releasing version `v0.4.0`.

# Code level changes
* Create a new branch.
* Update the internal and marketing version: `agvtool next-version -all && agvtool new-marketing-version $VERSION_NUMBER`.
    > agvtool next-version -all && agvtool new-marketing-version 0.4.0
* Update `*.podspec` to appropriate new version.
* Verify `*.podspec` contains correct `deployment_target`, `source_files`, `frameworks` and other attributes if it was changed in the release.
* If this is a minor version, update versions in `README.md`.
* If changes were made to `Requirements` or `Installation` process - verify those sections are updated accordingly.
* Create a new PR.
* Once the PR is merged, pull `master` locally.
* Create a new tag, example: 
    > git tag v0.4.0
* Push the tag: 
    > git push origin v0.4.0

# Making the releases
* Go to https://github.com/mapbox/turf-swift/releases
* Click Edit the draft release.
* Make sure that current Draft Release is tagged `v0.4.0` and `Publish release` it.
* Click Draft a new release
* In the Tag version dropdown, select the new tag (or write down expected tag name) for the future version(`v0.4.1` for example).
* Prepend the changes with: `[Changes](https://github.com/mapbox/turf-swift/compare/v0.4.0...v0.4.1) since [v0.4.0](https://github.com/mapbox/turf-swift/releases/tag/v0.4.0):`.
* Make sure you are using the appropriate version number
* Click `Save Draft`.

# Pushing to CocoaPods

Make sure you use CocoaPods 1.7.0 or newer.

> pod repo update && pod trunk push Turf.podspec

If pod trunk push command fails due to warnings, open an issue about the warnings. If the warnings are benign, then rerun the rest of the commands passing `--allow-warnings`.

# Finally
* Move unfinished tickets and open PRs off of the milestone corresponding to this release and onto an upcoming milestone, and close the current milestone.