# securid-skills

A personal collection of agent skills I use across my development workflow. Clone this repo and copy the skills you need into your local skills folder (e.g. `~/.claude/skills/` or `~/.agents/skills/`).

## Skills

### jira-attachment

Downloads attachments (screenshots, PDFs, logs) from Jira issues via the REST API so your agent can actually *read* them. This is essential when investigating Jira issues because the Atlassian MCP only returns attachment metadata — the actual files (which usually contain the critical bug evidence) need to be fetched separately.

#### Setup

**1. Create a `.netrc` file**

Create (or edit) `~/.netrc` with your Jira credentials:

```
machine ORG_URL.atlassian.net
login user@org.de
password {unscoped-api-token}
```

Replace `ORG_URL` with your Atlassian site name, `user@org.de` with your Jira login email, and `{unscoped-api-token}` with an [Atlassian API token](https://id.atlassian.com/manage-profile/security/api-tokens) (must be unscoped).

Make sure the file is only readable by you:

```bash
chmod 600 ~/.netrc
```

**2. Download and configure the skill**

Clone this repo and open the skill file:

```bash
git clone <this-repo-url>
```

In `skills/engineering/jira-attachment/SKILL.md`, replace the two placeholders:

- `{ORG}` → your organisation name (used in the skill description)
- `{ORG_URL}` → your Atlassian site prefix (e.g. `mycompany` for `mycompany.atlassian.net`)

**3. Place the skill**

Copy the skill folder into your agent's skills directory:

```bash
cp -r skills/engineering/jira-attachment ~/.claude/skills/jira-attachment
```

The final path should be `~/.claude/skills/jira-attachment/SKILL.md`. After that, any agent session will automatically pick up the skill.