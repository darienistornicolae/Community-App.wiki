##### Step 1: Creating a New Feature Branch
- Whenever you start working on a new feature, create a new feature branch on the upstream repository.
- The name of this branch should start with `feature/`, e.g., `feature/migrate-reviews` or `feature/ma-15895-migrate-reviews`.
- This branch will serve as the main integration point for all sub-features related to this feature.

```NOTE: The feature branch should be created on the upstream repository```
```
git checkout main
git pull origin main
git checkout -b feature/ma-030125-create-firebase-manager
git push origin feature/ma-030125-create-firebase-manager
```
```NOTE: Please rebase the feature branch on to master every other day to avoid conflicts```
```
git checkout feature/ma-030125-create-firebase-manager
git pull --rebase origin main
```

```NOTE: Please rebase the sub-feature branch on to upstream feature branch every other day to avoid conflicts```

##### Step 2: Code Review
- Ensure that all PRs from your forked repo to the upstream `feature/` branch are thoroughly reviewed before merging.
- Once the review is complete and any requested changes are made, merge the PR into the `feature/` branch. We would require minimum one approval for merging this PR.
 