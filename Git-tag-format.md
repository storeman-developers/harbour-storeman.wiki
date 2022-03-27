### Summary

From 27 March 2022 on, for releases git tags are being used which conform to `sfosX.Y[.Z]/<version>-<release>`, e.g., `sfos4.2/0.3.0-2` as a tag name, which results at Jolla's OBS ([build.sailfishos.org](https://build.sailfishos.org/)) in, e.g., `harbour-storeman-0.3.0-1.13.1.jolla.armv7hl.rpm`.

### Requirements

* There must be an identifier in the tag names for releases which differentiates between the release branches, because git-tags are global for a repository, i.e., one cannot use the same tag name multiple times in different branches.  Hence simply use the release branch name for that.
* Have the regular `%version-%release` from the spec file in the tag names, because that is how the RPMs built at GitHub are named.


### Analysis of `tar_git`

Note that ŞUSE's `tar_scm` is something different (though it also supports git / GitHub) and not installed at [build.sailfishos.org](https://build.sailfishos.org/).

Jolla's `tar_git`'s source code repository: https://github.com/MeeGoIntegration/obs-service-tar-git<br />
The shell script, which does the job: https://github.com/MeeGoIntegration/obs-service-tar-git/blob/master/tar_git

I went through it until I fully understood the parsing of tags:
1. A valid tag for `tar_git` may contain at most a single dash ("-").  The sub-string starting at the dash is discarded.
2. A valid tag for `tar_git` may be prefixed by either a small "v" or a "vendor string" ending in a slash ("/").  The "v" or the "vendor string" including the slash are discarded.
3. The resulting, stripped tag must conform to the extended regular expression (ERE) `^[[:digit:]]+\.[[:alnum:].~+]*$` (but is actually [written much more complicated](https://github.com/MeeGoIntegration/obs-service-tar-git/blob/master/tar_git#L406)) and originate from the branch provided by the `branch` parameter, otherwise it is discarded.
4. If there is no valid tag or if a commit ID (short-hash) was provided, `tar_git` [looks for the "closest" tag](https://github.com/MeeGoIntegration/obs-service-tar-git/blob/master/tar_git#L960) which fulfils aforementioned rules (i.e., runs through steps 1 to 3 with it), but misses to filter for the branch provided by the `branch` parameter.  It then appends a date string and a short-hash, which are a clear indication that this code path was used.

Because older release tags always contained two dashes, they were discarded and the alternate code path found `v0.2.12-master` as then newest "valid" tag (although referring to the master branch instead one of the release branches) and used it.

Once understood how it works, one can play with it: For `1.2.3+git1`, `1.2.3~git1` and `1.2.3.git1` the whole string will become part of the RPM file-name, for `1.2.3-git1`, `git1/1.2.3`  and `foo/1.2.3-bar` only the `1.2.3`.


### Usage of the `token` parameter

When the `token` parameter contains a non-empty string (not a regular expression), this is used as a sub-string a valid tag must match to, otherwise the tag is discarded.  Hence `sfos` can be used as a token.