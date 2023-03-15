### Summary

From 11 March 2023 on, for releases git tags are used which conform to `sfosX.Y[.Z]_releaseN/<version>` with `<version>` being a semantic version and `N` being a natural number ≥ 1 and `releaseN` also the set RPM `Release:` tag (i.e., content of `%{release}`), e.g., `sfos4.2_release5/0.3.0` as a tag name, which results at Jolla's OBS ([build.sailfishos.org](https://build.sailfishos.org/)) in, e.g., `harbour-storeman-0.3.0-1.13.1.jolla.armv7hl.rpm` as the resulting RPM file name, with its spec file initially containing `Version: 0.3.0` and `Release: sfos4.2_release5`, but the release is overwritten later in the build process.

Similarly alpha, beta or release candidate (rc) versions are tagged as `sfosX.Y[.Z]_{alpha|beta|rc}N/<version>` (e.g., `sfos4.2_beta5/0.3.0`) and `Release:` set to `{alpha|beta|rc}N`, which results at Jolla's SailfishOS-OBS in, e.g., `harbour-storeman-0.3.0-1.7.1.jolla.armv7hl.rpm`.

Note that the `Release:` field must always be altered for GitHub (i.e., no two `{alpha|beta|rc|release}N` releases are allowed to exist for the same `Version:`) to achieve the correct order of releases, while the SailfishOS-OBS will do that automatically, but separately for each OBS repository!

The `sfosX.Y[.Z]` denotes the branch in which the tag is set and the `{alpha|beta|rc|release}` the expected status of the software.  Hence other identifiers such as `adud` may be used to *not* trigger a build at GitHub and specific SailfishOS-OBS repositories, if the corresponding CI workflows are configured correspondingly (as they should, but currently also include `test` and nothing (i.e., only `sfosX.Y[.Z]/`) as a valid identifiers to trigger a CI run).


### Requirements

* There must be an identifier in the tag names for releases which differentiates between the release branches, because git-tags are global for a repository, i.e., one cannot use the same tag name multiple times in different branches.  Hence simply use the release branch name for that.
* Have the regular `%version` from the spec file in the tag names, because that is how the RPMs built at GitHub are named.
* [Non-requirement] It is very useful to also use `%release` in the git tag names, but the classical use in the form of `%version-%release` does not work if both, SailfishOS-OBS and compiling using the unaltered spec file shall be supported.  Hence the `%release` string is used in the tag prefix as denoted above.


### Analysis of `tar_git`

Note that SUSE's `tar_scm` is something different (though it also supports git / GitHub) and not installed at [build.sailfishos.org](https://build.sailfishos.org/).

Jolla's `tar_git`'s source code repository: https://github.com/MeeGoIntegration/obs-service-tar-git<br />
The shell script, which does the job: https://github.com/MeeGoIntegration/obs-service-tar-git/blob/master/tar_git

#### Tag parsing
I went through its state as of 2020-12-14 to (at least) 2023-03-15 until I fully understood the parsing of tags:
1. A valid tag for `tar_git` may be prefixed by either a small "v" or a "vendor string" ending in a slash ("/"), [see lines 376-387](https://github.com/MeeGoIntegration/obs-service-tar-git/blob/3affb34c2c1d0f565afec8761f451e67cf46661b/tar_git#L376-L387): Both are cut out, a "v" is discarded, but a "vendor string" is prepended (without the slash) to the release field in the spec file (but see 6.).
2. A valid tag for `tar_git` may contain at most a single dash ("-").  If the sub-string starting with the dash conforms to the extended regular expression (ERE) `\-[[:alnum:]]+$`, it is put into the release field (without the dash and directly appended to a "vendor string") and the part up to the dash into the version field by `tar_git`.  Hence a valid tag can be used to fully rewrite the version and release fields in the spec file, before OBS builds this package (but see 6.), [see lines 389-396](https://github.com/MeeGoIntegration/obs-service-tar-git/blob/3affb34c2c1d0f565afec8761f451e67cf46661b/tar_git#L389-L396).
3. The resulting, stripped tag must conform to the extended regular expression (ERE) `^[[:digit:]]+\.[[:alnum:].~+]*$` (but is actually [written much more complicated](https://github.com/MeeGoIntegration/obs-service-tar-git/blob/3affb34c2c1d0f565afec8761f451e67cf46661b/tar_git#L406)) and originate from the branch provided by the `branch` parameter, otherwise it is discarded.
4. If there is no valid tag or if a commit ID (short-hash) was provided, or if a `branch` parameter is set and either no `revision` is set or in this Git branch commits exist newer than the tag referenced by the `revision` parameter, `tar_git` [looks for the "closest" tag in the function `set_versha`](https://github.com/MeeGoIntegration/obs-service-tar-git/blob/3affb34c2c1d0f565afec8761f451e67cf46661b/tar_git#L931-L999) which fulfils aforementioned rules (i.e., runs through steps 1 to 3 with it), but misses to filter for the branch provided by the `branch` parameter (i.e., it searches in *all* branches).  Still, it uses the value of the `branch` parameter, or if none is provided, the branch name in which the "closest" tag was found to construct a new version string, which comprises: The processed name of the "closest" tag, a `+`, the branch name, a `.`, a date-time string (`YYYYMMDDhhmmss`), the number of commits since the "closest" tag in the branch it resides enclosed in dots `.<n>.`, a `g` if newer commits exist in the branch referenced by `branch` than the tag referenced by `revision`, and the short-hash of the latest commit, resulting in, e.g., `0.5.2+main.20230129011931.6.g584263a` with `0.5.2-3` as "closest" tag found.  Note that if the "closest" tag determined does not originate from the branch provided by the `branch` parameter, still this parameter is inserted in the constructed string, despite using a Git checkout from another branch.
5. The result of this processing replaces the original `Version:` string in the RPM spec file, which can be viewed on a package's page in the SailfishOS-OBS.
6. Note that, when a package is built by the SailfishOS-OBS, also a new release string is constructed, comprising a `1.`, the package revision at OBS and `.1.jolla`.  This is *not* visible in the processed RPM spec file of a package, because it is done while building a package.

For example, when using `sfos4.2/0.3.0-5` as a tag name for the `harbour-storeman` app, this results in, e.g., `harbour-storeman-0.3.0-1.13.1.jolla.armv7hl.rpm` as a final package name.

#### The `token` parameter
When the `token` parameter contains a non-empty string (not a regular expression), this string is used as a sub-string an original (i.e., unprocessed) git tag must match to, otherwise the tag is discarded.  Note that such a git tag is then subjected to the processing described in steps 1 to 4, above.  Hence for the aforementioned example using the `harbour-storeman` app, `sfos` would be a suitable `token`.  Or when marking release versions with the string `release` in Git tags (e.g., `1.2.3-release2`), the string `release` is a suitable `token` to filter for.

#### Examples

Once understood how `tar_git`'s parsing of Git tags works,, one can play with it: For `1.2.3+git1`, `1.2.3~git1` and `1.2.3.git1` the whole string will become part of the RPM file-name; for `1.2.3-git4`, `git4/1.2.3`  and `git/1.2.3-4` only the `1.2.3` and the release field will be initially set to `git4` for the latter three examples (which is later substituted by `1.I.1`).

**Counter-examples**

Because older release tags for `harbour-storeman` always contained two dashes, they were discarded and the alternate code path found `v0.2.12-master` as the newest "valid" tag (although referring to the master branch instead one of the release branches the `branch` parameter was set to) and used by `tar_git`.

#### Source archive name
`tar_git` always renames the source archive to `<name>-<version>.<extension>`, while retaining the name and the extension, there seems to be no way to achieve `<name>-<version>-<release>.<extension>` as its source archive.  If no valid {https|http|ftp} path to a source archive is provided, it performs a git check-out using the tag determined as described above.

Hence the `%prep` section of a spec file **must** contain [`%autosetup`](https://rpm-software-management.github.io/rpm/manual/autosetup.html) or `%setup [-q] [-n %{name}-%{version}]`, but no other `-n` parameter can be used (which might as well be omitted)!

### Changelog extraction / processing
\<ToDo\>