# Feature Workflow (Create → Push → PR)
## Create branch
```bash
git fetch origin
git switch main
git pull --ff-only
BR="feat/<short-slug>" # or fix/, chore/
git switch -c "$BR"
```
## Code & commit
```bash
git add -A
git commit -m "feat: <what/why>"
```
## Push to GitHub
```bash
git push -u origin "$BR"
```
## Open PR
* GitHub UI: open your branch → Compare & pull request → fill template.
* GitHub CLI (optional):
```bash
gh pr create --fill --base main --head "$BR" --draft
```
## PR template essentials
* What (summary), Why (problem / link issue), How (approach)
* Tests (how verified), Impact (migrations/config/docs)
* Mark Draft until CI passes.