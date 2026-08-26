# Supershoff shared automation

This repository owns reusable GitHub Actions workflows for the Supershoff organization.

## Claude implementation workflow

Participating repositories keep a small event-trigger workflow that calls:

```yaml
uses: Supershoff/.github/.github/workflows/claude-implement.yml@main
secrets: inherit
```

The caller must grant `contents`, `pull-requests`, `issues`, and `id-token` write permissions. Only repository owners, organization members, or collaborators should be allowed to trigger the workflow.

The reusable workflow expects the organization Actions secret `CLAUDE_CODE_OAUTH_TOKEN`. Keep that secret organization-scoped with **selected repository** visibility so credentials are managed in one place without automatically granting every current or future repository access.

Runs use ephemeral GitHub-hosted workers. Organization-owned self-hosted runners are deliberately excluded because issue and repository content are untrusted automation inputs.

Claude implementation pull requests are opened as drafts and must be reviewed and merged by a maintainer.
