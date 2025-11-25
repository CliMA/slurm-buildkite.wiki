To avoid unnecessary Julia precompilation in tests, our Buildkite pipelines set JULIA_DEPOT_PATH so multiple agents can share the same precompilation cache.

Sometimes these shared depots get corrupted, causing unexpected errors.

To clear a shared depot, open the [clear-depot](https://buildkite.com/clima/clear-depot/), pipeline, click New Build, and enter the target pipeline’s slug (buildkite.com/clima/pipeline-slug) as the build message.



<img width="801" height="544" alt="Screenshot 2025-11-25 at 11 24 00 AM" src="https://github.com/user-attachments/assets/c11d6948-928c-4afd-846d-7f706c461562" />
