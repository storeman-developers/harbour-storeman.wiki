**Git commit workflow for Storeman**

This is the commit workflow @mentaljam designed and used for his OpenRepos client app `harbour-storeman`.

<br />
&nbsp;Pull requests<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;│<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;▼

`devel` branch ───► `master` branch ─┬─► `sfos3.2` branch

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;├─► `sfos3.3` branch

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;└─► `sfos4.2` branch

<br />

The only exception from this scheme are SailfishOS release specific commits, for which pull requests are directed at a single (or multiple, but never all, logically) release branch out of {`sfos3.2`,`sfos3.3`,`sfos4.2`}.

<br />

All these branches are automatically build checked:

- The `devel` branch and pull requests aiming at it are build checked by a GitHub-actions build-runner after each new commit.
- The `master` branch is build checked as `harbour-storeman-testing` at the SailfishOS-OBS after each new commit.
- The release branches `sfos3.2`, `sfos3.3` or `sfos4.2` are build as `harbour-storeman-sfosX.Y` at the SailfishOS-OBS after a new tag has been set at GitHub and in their `_sources` file at OBS.

<br />

The tiny differences compared to @mentaljam's original scheme are:

- The `dev` branch was renamed to `devel`.
- The `devel` (ex-`dev`) branch is auto-build at GitHub (again) for a tighter integration and quicker feedback, because the build results are directly displayed in pull requests.
- The `master` branch instead of the `devel` (ex-`dev`) branch is build checked as `harbour-storeman-testing` at the SailfishOS-OBS.

<br />

Reference: See [issue #163](https://github.com/storeman-developers/harbour-storeman/issues/163).