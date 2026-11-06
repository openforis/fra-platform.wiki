1. Create a new branch from the issue using Github UI
2. Checkout to the branch in terminal by pasting the code from GitHub
3. `gh extension install github/gh-stack` (once, first time)
4. `gh stack init --base 1234-feature 1234-feature-part-1` <--- creates the branch locally if it doesn't already exist
5. Commit as you normally would using `git commit -m ".."` or using editor
6. `gh stack submit` <--- pushes and opens the PR, links it into a stack on GitHub
7. `gh stack add 1234-feature-part-2` <--- creates the next branch on top
8. Commit as you normally would using `git commit -m ".."` or using editor
9. `gh stack submit`
10. `gh stack view` <--- shows the stack


11. Finally, manually open the `development <- feature` main PR if it doesn't already exist


---

Commands above:
```
gh extension install github/gh-stack
gh stack init --base 1234-feature 1234-feature-part-1
git commit -m ".."
gh stack submit
gh stack add 1234-feature-part-2
gh stack view
gh pr create --draft --base development --head 1234-feature --title "1234 - Feature" --body ""
```