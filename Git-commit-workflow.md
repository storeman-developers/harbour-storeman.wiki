**Git commit workflow for Storeman**

This is the commit workflow @mentaljam designed and used for his OpenRepos client app `harbour-storeman`.

<br />
&nbsp;Pull requests<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;│<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;▼

`devel` branch ───► `master` branch ─┬─► `sfos3.3` branch

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;├─► `sfos4.2` branch

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;└─► `sfos3.2` branch

<br />

The only exception from this scheme are SailfishOS release specific commits, for which pull requests are directed at a single (or multiple, but never all, logically) release branch out of {`sfos3.2`,`sfos3.3`,`sfos4.2`}.<br />
Note that above diagram also tries to depict that the `sfos3.3` branch should not contain branch-specific commits (*to be checked*) compared to `master` or `devel` (i.e., these are just temporal stages), in contrast to the `sfos3.2`- and `sfos4.2`-branches, which do differ by code and configuration specifically for the SailfishOS releases they support.

<br />

All these branches are automatically build checked:

- The `devel` branch and pull requests aiming at it are build checked by a GitHub-actions build-runner after each new commit.
- The `master` branch is build checked as `harbour-storeman-testing` at the SailfishOS-OBS after each new commit.
- The release branches `sfos3.2`, `sfos3.3` or `sfos4.2` are build as `harbour-storeman-sfosX.Y` at the SailfishOS-OBS after a new tag has been set at GitHub and in their `_sources` file at OBS.

<br />,`sfos3.3`,

The tiny differences compared to @mentaljam's original scheme are:

- The `dev` branch was renamed to `devel`.
- The `devel` (ex-`dev`) branch is auto-build at GitHub (again) for a tighter integration and quicker feedback, because the build results are directly displayed in pull requests.
- The `master` branch instead of the `devel` (ex-`dev`) branch is build checked as `harbour-storeman-testing` at the SailfishOS-OBS.

<br />

Reference: See [issue #163](https://github.com/storeman-developers/harbour-storeman/issues/163).