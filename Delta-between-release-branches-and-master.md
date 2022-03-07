**Differences between the release branches and the master branch**

The prefix for all mentioned suffixes below is `harbour-storeman`.

Note that the single commit, which makes up the difference between v0.2.10 and v0.2.11, only was destined for the `sfos4.2` branch.

* `sfos4.2` branch for Sailfish&nbsp;OS releases ≥ 4.2.0, which was consumed by [the **suffix-less** sub-repo at mentaljam's OBS](https://build.sailfishos.org/project/show/home:mentaljam), is consumed by [the **suffix-less** sub-repo at poetaster's OBS sub-project `storeman`](https://build.sailfishos.org/project/show/home:poetaster:storeman) and shall be consumed by [the "**\*-sfos4.2**" sub-repo at OBS](https://build.sailfishos.org/project/show/sailfishos:chum).<br /><br />
  What is in this branch, but not in master: https://github.com/storeman-developers/harbour-storeman/compare/master...sfos4.2<br />
  On first sight this is looking fine and reasonable.

* `sfos3.3` branch for Sailfish&nbsp;OS releases from 3.3.0 to 4.1.0, which was consumed by [the "**\*-sfos3.4**" sub-repo at OBS](https://build.sailfishos.org/project/show/home:mentaljam), is consumed by [the "**\*-sfos3.3**" sub-repo at poetaster's OBS](https://build.sailfishos.org/project/show/home:poetaster) and shall be consumed by [the "**\*-sfos3.4**" sub-repo at OBS](https://build.sailfishos.org/project/show/home:mentaljam).<br /><br />
  What is in this branch, but not in master: https://github.com/storeman-developers/harbour-storeman/compare/master...sfos3.3<br />
  These minor differences seem to be mishaps, which should be double-checked and likely eliminated; i.e., eventually there should be no difference between master and the `sfos3.3` release branch.

* `sfos3.2` branch for Sailfish&nbsp;OS releases ≤ 3.2.1 (the SailfishOS-OBS does only offer 3.2.1 and 3.1.0 in this range, i.e., it lacks 3.2.0 and < 3.1.0), aiming at [the "**\*-sfos3.2**" sub-repo at OBS](https://build.sailfishos.org/project/show/home:mentaljam).<br /><br />
  What is in this branch, but not in master: https://github.com/storeman-developers/harbour-storeman/compare/master...sfos3.2<br />
  Some of these minor differences are same mishaps as in the bullet point before, which should be eliminated, others are necessary differences.

Note that there is another `harbour-storeman` repository at OBS with the suffix `*-testing`, which is fed from the `dev` branch.
I would appreciate, if you also replicate the fifth sub-repo *-testing with the same targets as the sfos3.3 one: 3.3.0, 3.4.0, 4.0.1 & 4.1.0