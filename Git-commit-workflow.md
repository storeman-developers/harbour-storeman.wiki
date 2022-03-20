**Git commit workflow for Storeman**

This is the commit workflow @mentaljam originally designed and which is still used for the OpenRepos client app `harbour-storeman`.

<br />
&nbsp;Pull requests&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Release branch specific PRs<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;│&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;│<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;▼&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;│

`devel` branch ───► `master` branch ─┬─► `sfos3.3` branch ◄─┤

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;├─► `sfos4.2` branch ◄─┤

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;└─► `sfos3.2` branch ◄─┘

<br />

Mind that only the release branch specific commits, for which pull requests are directed at a single (or multiple, but never all, logically) git branch out of {`sfos3.2`,`sfos3.3`,`sfos4.2`}, might be "squash merge"-commits (regular merge commits should only be deliberately used in select cases for these branches, and rebase commits solely when you really know what you are doing).<br />
All "horizontal" pull requests (i.e., from `devel` to `master` and from `master` to the release branches) *must* be regular merge commits, except for PRs compriesd of a  single commit for which a "merge commit" is adequate (i.e., better than a regular commit, which is also working)!

Note that above diagram also tries to depict that the `sfos3.3` branch should not contain branch-specific commits (*to be checked*) compared to `master` or `devel` (i.e., these are just temporal stages), in contrast to the `sfos3.2`- and `sfos4.2`-branches, which do differ by code and configuration specifically for the SailfishOS releases they support.

Also note that the basic idea is to accumulate pull requests (PRs) merged into the `devel` branch, move them in tranches (i.e., from time to time) into the `master` branch (which is subjected to different CI builds for quality assurance, see below).  When preparing for a release, PRs are posed from the `master` branch to the release branches, so the CI for these PRs runs the actual code which would be released when these PRs are merged.

<br />

All these branches are automatically build checked via continuous integration (CI):

- Pull requests aiming at the `devel` branch are build checked by a GitHub-actions build-runner when posing a PR and for each new commit to the source branch as long as a PR is open.
- *ToDo:* The `master` branch is build checked as `harbour-storeman-testing` at the SailfishOS-OBS for each pull request to it (from the `devel` branch, which is its only source branch).
- Pull requests aiming at the release branches {`sfos3.2`,`sfos3.3`,`sfos4.2`} (primarily from the `master`branch) are build checked by a GitHub-actions build-runner when posing a PR and for each new commit to the source branch as long as a PR is open.
- *ToDo:* The release branches `sfos3.2`, `sfos3.3` and `sfos4.2` branch is build checked as `harbour-storeman-testing` at the SailfishOS-OBS for each pull request to them at the `harbour-stroreman-ci` subproject
- The release branches `sfos3.2`, `sfos3.3` and `sfos4.2` are build as `harbour-storeman-sfosX.Y` packages (each for a non-overlapping range of SFOS release targets) by a GitHub-actions build-runner at GitHub after a new tag has been set.  They are ultimately build as releases at the SailfishOS-OBS when this tag has been copied to their `_sources` files at OBS.

<br />

The tiny differences compared to @mentaljam's original scheme are:

- The `dev` branch was renamed to `devel`.
- The `devel` (ex-`dev`) branch is auto-build at GitHub for a tighter integration and quicker feedback, because the build results are directly displayed and build-logs accessible in pull requests.
- The `master` branch instead of the `devel` (ex-`dev`) branch is build checked as `harbour-storeman-testing` at the SailfishOS-OBS.

<br />

Reference: See [issue #163](https://github.com/storeman-developers/harbour-storeman/issues/163).