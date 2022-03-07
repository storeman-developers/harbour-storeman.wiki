**Differences between the release branches and the master branch**
* `sfos4.2` branch for SFOS ≥ 4.2.0, aiming at [the **suffix-less** sub-repo at OBS](https://build.sailfishos.org/project/show/home:mentaljam).<br />
  What is in this branch, but not in master: https://github.com/storeman-developers/harbour-storeman/compare/master...sfos4.2<br />
  On first sight this is looking fine and reasonable.<br />
* `sfos3.3` branch for SFOS 3.3.0, 3.4.0, 4.0.1 & 4.1.0, aiming at [the "**\*-sfos3.4**" sub-repo at OBS](https://build.sailfishos.org/project/show/home:mentaljam).<br />
  What is in this branch, but not in master: https://github.com/storeman-developers/harbour-storeman/compare/master...sfos3.3<br />
  These minor differences are mishaps, which should be eliminated; i.e., eventually there should be no difference between master and the `sfos3.3` release branch.<br />
* `sfos3.2` branch for SFOS 3.1.0 & 3.2.1 (Chum does not offer 3.2.0, but it would compile for that, too), aiming at [the "**\*-sfos3.2**" sub-repo at OBS](https://build.sailfishos.org/project/show/home:mentaljam).<br />
  What is in this branch, but not in master: https://github.com/storeman-developers/harbour-storeman/compare/master...sfos3.2<br />
  Some of these minor differences are same mishaps as in the bullet point before, which should be eliminated, others are necessary differences.<br />