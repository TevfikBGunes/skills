# Best Practices

## Branch Management

- Always create feature branches from `develop`
- Keep feature branches small and focused
- Regularly rebase on `develop`
- Delete merged branches after merge
- Never commit directly to `main` or `develop`

## Commits

- Write clear, descriptive commit messages
- Use Conventional Commits format
- Make atomic commits (one logical change per commit)
- Group related changes together
- Don't commit WIP or incomplete work

## Changesets

- Create changeset as soon as you start a feature
- Write clear summaries (they appear in CHANGELOG)
- Use appropriate bump types: `major` (breaking), `minor` (features), `patch` (fixes)
- Review CHANGELOG.md before releasing
- Don't forget to create changeset before PR

## Testing

- Run the repository's build and test suite (e.g. `pnpm build && pnpm test`) on feature branches before opening a PR
- Run tests on release/hotfix branches before merging to `main`
- Fix failing tests before merging
- Don't merge to `develop` or `main` with failing tests

## Releases

- Run tests on the release branch before merging to main
- Review CHANGELOG.md before merging to main
- Tag releases with semantic versioning
- Back-merge release branches to develop
- Deploy to staging before production

## Hotfixes

- Only use for critical production bugs
- Keep hotfixes minimal and focused
- Test thoroughly before merging
- Back-merge to develop immediately
- Don't add new features in hotfixes
