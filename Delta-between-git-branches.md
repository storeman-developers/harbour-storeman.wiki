**Differences between the release branches and the master branch**

The prefix indicated by "**\***" for all mentioned suffixes below is `harbour-storeman`.

* `sfos4.2` branch for Sailfish&nbsp;OS releases ≥ 4.2.0, which is consumed at the Sailfish-OBS by the **suffix-less** package at [home:mentaljam](https://build.sailfishos.org/project/show/home:mentaljam), the "**\*-sfos4.2**" package at [home:olf's sub-project `harbour-storeman`](https://build.sailfishos.org/project/show/home:olf:harbour-storeman) ~~and [SailfishOS:Chum](https://build.sailfishos.org/package/show/sailfishos:chum/harbour-storeman-sfos4.2) / [SailfishOS:Chum testing](https://build.sailfishos.org/package/show/sailfishos:chum:testing/harbour-storeman-sfos4.2)~~ ([no longer](https://github.com/sailfishos-chum/main/issues/77#issuecomment-1367516713)).
  
  What is in this branch, but not in master: https://github.com/storeman-developers/harbour-storeman/compare/master...sfos4.2<br />
  As of 30 March 2022 this looks fine and reasonable.

* `sfos3.3` branch for Sailfish&nbsp;OS releases from 3.3.0 to 4.1.0, which is consumed by the "**\*-sfos3.3**" package at [home:mentaljam](https://build.sailfishos.org/project/show/home:mentaljam), at [home:olf's sub-project `harbour-storeman`](https://build.sailfishos.org/project/show/home:olf:harbour-storeman) ~~and [SailfishOS:Chum](https://build.sailfishos.org/package/show/sailfishos:chum/harbour-storeman-sfos3.3) / [SailfishOS:Chum testing](https://build.sailfishos.org/package/show/sailfishos:chum:testing/harbour-storeman-sfos3.3)~~ ([no longer](https://github.com/sailfishos-chum/main/issues/77#issuecomment-1367516713)).
  
  What is in this branch, but not in master: https://github.com/storeman-developers/harbour-storeman/compare/master...sfos3.3<br />
  As of 30 March 2022 this looks fine and reasonable.

* `sfos3.2` branch for Sailfish&nbsp;OS releases from 3.1.0 to 3.2.1, which is consumed by the "**\*-sfos3.2**" package at [home:mentaljam](https://build.sailfishos.org/project/show/home:mentaljam), at [home:olf's sub-project `harbour-storeman`](https://build.sailfishos.org/project/show/home:olf:harbour-storeman) ~~and [SailfishOS:Chum](https://build.sailfishos.org/package/show/sailfishos:chum/harbour-storeman-sfos3.2) / [SailfishOS:Chum testing](https://build.sailfishos.org/package/show/sailfishos:chum:testing/harbour-storeman-sfos3.2)~~ ([no longer](https://github.com/sailfishos-chum/main/issues/77#issuecomment-1367516713)).
  
  What is in this branch, but not in master: https://github.com/storeman-developers/harbour-storeman/compare/master...sfos3.2<br />
  As of 30 March 2022 this looks fine and reasonable.

* Note that there is another `harbour-storeman` package at [home:olf's OBS sub-project `harbour-storeman-testing`](https://build.sailfishos.org/project/show/home:olf:harbour-storeman-testing) with the suffix `*-testing`, which is fed from the `master` branch.  This is likely compiled against the newest Sailfish&nbsp;OS release target, hence it may not run on older Sailfish&nbsp;OS releases.  Mind that the `master` and the `devel` branches contain code aimed at Sailfish&nbsp;OS releases from 3.3.0 to 4.1.0, hence the "share" functionality will not work on Sailfish&nbsp;OS releases ≥ 4.2.0.

The Storeman installer resides in a sibling repository: https://github.com/storeman-developers/harbour-storeman-installer<br />
It is a "noarch" package which works on all CPU-architectures and should work on all Sailfish&nbsp;OS releases of the last couple of years.<br />

Mind that Storeman proper is currently provided for Sailfish&nbsp;OS releases ≥ 3.1.0, only.

Note that the single commit, which makes up the difference between v0.2.10 and v0.2.11, only was destined for the `sfos4.2` branch.
