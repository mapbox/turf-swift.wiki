The following guide will include version names to illustrate releasing version `v0.4.0`.

# Code level changes
* Create a new branch.
* Run `./scripts/update-version.sh v9.8.7`, where _9.8.7_ is the semver-compliant version. Commit the resulting changes with a commit message like v9.8.7 and open a PR to get it reviewed and merged.
* Once the PR is merged, pull `main` locally.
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

## Update the documentation

_Takes less than 5 minutes_

Publish the new release’s docset by running the following commands:

```bash
git checkout v#.#.#
OUTPUT=#.#.# ./scripts/document.sh
git add #.#.# && git checkout gh-pages && git pull && git commit -m v#.#.# && git push
git checkout -
```

# Finally
* Move unfinished tickets and open PRs off of the milestone corresponding to this release and onto an upcoming milestone, and close the current milestone.