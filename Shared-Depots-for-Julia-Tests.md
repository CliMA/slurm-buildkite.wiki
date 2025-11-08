This page contains information about setting up shared depots to reuse precompiled code in multiple Julia processes. The [JULIA_DEPOT_PATH](https://docs.julialang.org/en/v1/manual/environment-variables/#JULIA_DEPOT_PATH) environment variable is used to control where precompiled packages are loaded from.
Reusing a shared depot prevents multiple processes with the same environment from recompiling the same code. This can be done by setting the following in your Buildkite pipeline:

```
env:
  JULIA_DEPOT_PATH: "${BUILDKITE_BUILD_PATH}/${BUILDKITE_PIPELINE_SLUG}/depot/default"
```

# Clearing Corrupted Depots

Sometimes the files in a shared depot get corrupted, and the depot must be cleared and rebuilt. We have a special [pipeline to clear depots](buildkite.com/clima/clear-depot). 

To add your pipeline's shared depot to this system, simply add your pipeline slug to the list in the [steps](https://buildkite.com/clima/clear-depot/settings/steps). Then, to clear the depot, click `New Build`, then `Options`, and enter `slug=<pipeline-name>` in the `Environment Variables` box. Run the build. This build can then be rebuilt in the future to clear the depot again.