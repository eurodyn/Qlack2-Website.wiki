In [Qlack2](https://github.com/eurodyn/Qlack2) parent project you may find all the versions of the different components used throughout QLACK, including the version of Karaf we have used, e.g.

`<karaf.version>4.0.8</karaf.version>`

Please note that you may not _necessarily_ use the exact same version of Karaf in your own project using QLACK. In fact, Karaf's [PATCH level](http://semver.org/) updates are, usually, fully backwards compatible. However, in order for QLACK to be able to provide this flexibility you need to take care of a couple of things:

1. When possible, always prefer OSGi superclasses/interfaces instead of Karaf-specific ones (this should apply in general to your source code, not only in OSGi 👼 ).

2. Never define features using `${karaf.version}`. This binds your feature to a specific version and when someone else is trying to deploy it on a different version of Karaf it will fail.

3. If your project offers Karaf Shell commands, make sure you have these in a separate bundle. Also, if you provide a feature for your project make sure you do not include the commands bundle into the feature.