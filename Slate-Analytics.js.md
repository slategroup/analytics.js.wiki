This is a fork of the segmentio/analtyics.js repo with a branch from [@rcline's branch that replaces duo with npm](https://github.com/rcline/analytics.js/tree/replacing-duojs-with-npm-build-and-updated-libraries)

To add new integrations, see [this commit that removed them all](https://github.com/slategroup/analytics.js/pull/1/commits/ea89959415c716fc8446fb12bf3677b740040a30)

Adding a new integration to the build involves:

0. If not already a dependency (most things are), adding the integration to package.json
1. Updating integrations.js to include your new integration
2. Running make (see the MakeFile)

This will result in new analytics.js and analytics.min.js files. 

The point of step 1 is to not bloat the build size. We _could_ include every integration by default, but it would be muy grande.