**Differences between the release branches and the master branch**

The prefix for all mentioned suffixes below is `harbour-storeman`.

Note that the single commit, which makes up the difference between v0.2.10 and v0.2.11, only was destined for the `sfos4.2` branch.

* `sfos4.2` branch for Sailfish&nbsp;OS releases ≥ 4.2.0, which was consumed by [the **suffix-less** sub-repo at mentaljam's OBS](https://build.sailfishos.org/project/show/home:mentaljam), is consumed by [the **suffix-less** sub-repo at poetaster's OBS sub-project `storeman`](https://build.sailfishos.org/project/show/home:poetaster:storeman) and shall be consumed by [the "**\*-sfos4.2**" sub-repo at OBS](https://build.sailfishos.org/project/show/sailfishos:chum).
  
  What is in this branch, but not in master: https://github.com/storeman-developers/harbour-storeman/compare/master...sfos4.2<br />
  On first sight this is looking fine and reasonable.

* `sfos3.3` branch for Sailfish&nbsp;OS releases from 3.3.0 to 4.1.0, which was consumed by [the "**\*-sfos3.4**" sub-repo at OBS](https://build.sailfishos.org/project/show/home:mentaljam), but is consumed by [the "**\*-sfos3.3**" sub-repo at poetaster's OBS sub-project `storeman`](https://build.sailfishos.org/project/show/home:poetaster:storeman) and the same for [SailfishOS:Chum](https://build.sailfishos.org/package/show/sailfishos:chum/harbour-storeman) / [SailfishOS:Chum testing](https://build.sailfishos.org/package/show/sailfishos:chum:testing/harbour-storeman).
  
  What is in this branch, but not in master: https://github.com/storeman-developers/harbour-storeman/compare/master...sfos3.3<br />
  These minor differences seem to be mishaps, which should be double-checked and likely eliminated; i.e., eventually there should be no difference between master and the `sfos3.3` release branch.

* `sfos3.2` branch for Sailfish&nbsp;OS releases ≤ 3.2.1 (currently the Sailfish&nbsp;OS OBS does only offer 3.2.1 and 3.1.0 in this range, i.e., it lacks 3.2.0 and any < 3.1.0), which was consumed by [the "**\*-sfos3.2**" sub-repo at mentaljam's OBS](https://build.sailfishos.org/project/show/home:mentaljam), is consumed by [the "**\*-sfos3.2**" sub-repo at poetaster's OBS sub-project `storeman`](https://build.sailfishos.org/project/show/home:poetaster:storeman) and the same for [SailfishOS:Chum](https://build.sailfishos.org/package/show/sailfishos:chum/harbour-storeman) / [SailfishOS:Chum testing](https://build.sailfishos.org/package/show/sailfishos:chum:testing/harbour-storeman).
  
  What is in this branch, but not in master: https://github.com/storeman-developers/harbour-storeman/compare/master...sfos3.2<br />
  Some of these minor differences are same mishaps as in the bullet point before, which should be eliminated, others are necessary differences.

Note that there is another `harbour-storeman` sub-repository at the Sailfish&nbsp;OS OBS with the suffix `*-testing`, which is fed from the `dev` branch.  This is likely compiled against the newest Sailfish&nbsp;OS release target, hence it may not run on older Sailfish&nbsp;OS releases.  Mind that the `dev` branch contains code aimed at Sailfish&nbsp;OS releases from 3.3.0 to 4.1.0, hence the "share" functionality will not work on Sailfish&nbsp;OS releases ≥ 4.2.0.

The Storeman installer resides in a sibling repository: https://github.com/storeman-developers/harbour-storeman-installer<br />
It is a "noarch" package which works on all CPU-architectures and should work on all Sailfish&nbsp;OS releases of the last couple of years.<br />
Mind that Storeman proper is currently provided for Sailfish&nbsp;OS releases ≥ 3.1.0, only.  Although the package for Sailfish OS 3.1.0 may work on older Sailfish&nbsp;OS releases, when manually downloaded and installed (though unlikely for < 2.2.0).  As a last resort one can still download and install Storeman 0.2.8.