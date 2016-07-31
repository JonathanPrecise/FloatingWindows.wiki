Some of you may be wandering what each version name means. I mean, 0.5-alpha9?  
This page outlines the basics on version numbers.

# A word on channels and stability  
Alphas | Betas | Stable
------ | ----- | ------
This channel should be considered unstable, and *not suitable for daily use*. They are there for testers looking for the bleeding edge, and who are willing to help in the bug-squashing process. | This channel strike a balance between new features, and stability. For those wanting relatively new features without the instability in alphas, but *don't mind a bug or two*. | Recommended for everyone looking for a relatively rock-solid, (almost-)bug-free production release.

Versions 0.1* through 0.4* are strictly alpha releases.

# Before the 1.0 release  
## How betas are made  
Once we consider the 0.5-alpha branch to be stable enough, it will be promoted to 0.5-beta1. After that, a new 0.6-alpha branch will be created, and any further change would take effect on that line. Once that branch has matured and become stable, it will be promoted to 0.5-beta2. And so on.

## How stables are made  
Once we consider that the 1.0-alpha branch is stable enough, it will be promoted to 1.0-beta1. If any critical bug is found, fixes will go to the 1.0-abugfix1, until stable enough to be promoted to 1.0-beta2, and so on. Once all the critical bugs have been fixed, and it's fit for production, it will be promoted to 1.0, the first stable release.

# After the 1.0 release  
## Development cycle and release schedules  
After the 1.0 stable release, the beta channel will be one release ahead of the stable channel, and the alpha channel will be one release ahead of the beta channel.  
![Illustrative chart](https://raw.githubusercontent.com/JonathanPrecise/FloatingWindows/0.1alpha/wiki_res/version_chart.png)