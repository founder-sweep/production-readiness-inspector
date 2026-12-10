# Attach a FastAPI release review to a pull request

Copy [fastapi-release-review.yml](fastapi-release-review.yml) to `.github/workflows/` in the FastAPI repository. Run it manually first to compare the included synthetic snapshots, then open a pull request to compare its base and head.

The workflow runs a pinned Inspector revision on the GitHub runner and reads both source snapshots as data. Find the summary and the **fastapi-release-review** artifact on the workflow run linked from the pull request. The artifact contains `baseline.json` and `release-review.json` with source file references, findings and coverage. Share it with the same audience that can review the source.

The synthetic run resolves ten findings. In a project run, use the output as review evidence. Run your usual tests separately for application behavior and runtime health. The job uses read-only GitHub permissions and publishes the reports as a workflow artifact.
