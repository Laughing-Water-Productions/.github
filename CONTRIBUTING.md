# Contributing

## Branches
- main = production, develop = staging. Never commit to either directly.
- Branch from develop: feat/<thing>, fix/<thing>, chore/<thing>.
- Hotfixes branch from main: hotfix/<thing>.

## Pull requests
- Feature PRs target develop and are squash-merged.
- Releases: PR develop -> main titled "release: vX.Y.Z", merged with a MERGE COMMIT, then tagged.
- Hotfixes: PR into main (squash), tag a patch version; a bot opens the main -> develop back-merge (merge commit).
- PR titles use Conventional Commits; they become the commit message.

## Versions
Semantic versioning: breaking = major, feat = minor, fix = patch.
