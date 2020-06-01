## Git

### Git branch name convention.

The format to name a git branch is: **`category/TICKET-description`**.

Possible categories:

- `feature` - Feature added.
- `update` - Code update or enhancement.
- `bugfix` - Fix a bug.
- `docs` - Documentation in code or markdown.
- `chore` - Setup, building, testing or any other workflow process.

The ticket is the reference to a JIRA ticket or GitHub issue.

Examples:

- `feature/add-botton-component`
- `update/change-botton-danger`
- `docs/add-gitflow-documentation`

### Git commit messages

These are the Git commit messages formats:

- `feature: add a new feature with tests`
- `update: improve a current feature with tests`
- `bugfix: resolve a bugfix or issue with tests`
- `docs: update documentation either in code comments or markdown files`
- `chore: changes in the building, testing, or any other workflow processes`

They should be no more than 80 characters and should start with the category of
commit it is. Use verbs to start the first sentence when applicable.
