To create a new release version, run
```
npm version [minor/major]
```

This will create a commit with a version bump, together with a release artifact under `gen/scrollmaps-<version>.zip`. The zip file should be uploaded to [GitHub release](https://github.com/mauricelam/ScrollMaps/releases/new) and [Chrome web store](https://chrome.google.com/webstore/developer/edit/jifommjndpnefcfplgnbhabocomgdjjg).

A release artifact can be generated without a version bump using `grunt release`.