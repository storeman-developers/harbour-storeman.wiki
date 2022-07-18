**Git commit workflow for Storeman**

This is the commit workflow @mentaljam originally designed and which is still used for the OpenRepos client app `harbour-storeman`.

<br />
Pull requests&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Release branch specific PRs<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;│&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;│<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;▼&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;│

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`devel`───►`master`─┬─►`sfos3.3`&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;│

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;├─►`sfos4.2`◄─┤

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;└─►`sfos3.2`◄─┘

<br />

All "horizontal" pull requests (i.e., from `devel` to `master` and from `master` to the release branches) *must* be regular merge commits.  Do not perform "squash merge"-commits "horizontally", even though they are feasible for PRs comprising a single commit and look slightly nicer in the commit log than a regular merge commit, but "squash merges" might be harder to revert.  Hence stubbornly always performing merge commits "horizontally" is the rule of thumb.<br />
Release branch specific commits (i.e., pull requests which are directed at a git branch out of {`sfos3.2`,`sfos3.3`,`sfos4.2`}), should be "squash merge"-commits; regular merge commits may be deliberately used in select cases for these branches.

Note that above diagram also tries to depict that the `sfos3.3` branch should not contain branch-specific commits (except for the uncommented dependencies on SailfishOS release versions) compared to `master` or `devel` (i.e., these are just temporal stages), in contrast to the `sfos3.2`- and `sfos4.2`-branches, which do differ by code and configuration specifically for the SailfishOS releases they support.  For details see [the Wiki page "Differences between git branches"](https://github.com/storeman-developers/harbour-storeman/wiki/Differences-between-git-branches).

Also note that the basic idea is to accumulate pull requests (PRs) merged into the `devel` branch, move them in tranches (i.e., from time to time) into the `master` branch (which is subjected to different CI builds for quality assurance, see below).  When preparing for a release, PRs are posed from the `master` branch to the release branches, so the CI for these PRs runs the actual code which would be released when these PRs are merged.

The [CI and release building is described at its own Wiki page](https://github.com/storeman-developers/harbour-storeman/wiki/CI-and-release-building).

<br />

The few differences compared to @mentaljam's original scheme are:

- The `dev` branch was renamed to `devel`.
- The `devel` (ex-`dev`) branch is auto-build at GitHub for a tighter integration and quicker feedback, because the build results are directly displayed and build-logs accessible in pull requests.
- The `master` branch instead of the `devel` (ex-`dev`) branch is build checked as `harbour-storeman-testing` at the SailfishOS-OBS.

<br />

Reference: See [issue #163](https://github.com/storeman-developers/harbour-storeman/issues/163).