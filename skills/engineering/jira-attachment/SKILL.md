---
name: jira-attachment
description: Download attachments from {ORG} Jira issues via the REST API so they can be `Read` (screenshots, PDFs, logs). ALWAYS activate when investigating a Jira issue — to plan a fix, reproduce a bug, or understand a feature request — because the user$
---

# Jira attachment download

Site: `{ORG_URL}.atlassian.net`. Auth: HTTP Basic via `~/.netrc` (set up out of band).
Output dir: `/tmp/jira-attachments/` (created on demand; survives the session).

## When investigating an issue (primary workflow)

When the user asks you to investigate / plan / triage / fix a Jira issue:

1. Call `mcp__claude_ai_Atlassian__getJiraIssue` with `fields` including `"attachment"` (alongside whatever else you need — `summary`, `description`, `status`, `comment`, etc.).
2. If `fields.attachment` is non-empty, download **every** attachment relevant to the investigation before forming a plan:
   - Always download images (`image/*`) — they're almost always the bug evidence.
   - Download PDFs/text/logs if the issue references them.
   - Skip large media (> 10 MB) unless explicitly asked.
3. After download, `Read` each saved file so the contents enter context.
4. Only then synthesise the plan / answer.

Don't ask permission to download attachments on an issue you've been told to investigate — just do it and report what you found. If something looks irrelevant after the fact, say so.

## Download command

```bash
mkdir -p /tmp/jira-attachments
curl --netrc --fail --show-error --silent -L \
  -o "/tmp/jira-attachments/<ID>-<SAFE_FILENAME>" \
  "https://{ORG_URL}.atlassian.net/rest/api/3/attachment/content/<ID>"
```

- `<ID>`: from `attachment[].id` in the issue payload.
- `<SAFE_FILENAME>`: original filename with whitespace/shell-metachars replaced by `_`, extension preserved.
- If the target path already exists from earlier in the session, skip the curl and reuse it.

## Workflow B — by filename hint, no ID

When the user names a file but not the attachment ID:

1. `getJiraIssue` with `fields: ["attachment"]`.
2. Match `attachment[].filename` against the hint (case-insensitive, partial OK).
3. If multiple match, list candidates with sizes and ask which.
4. Use the chosen ID with the download command above.

If the issue has zero attachments, say so plainly.

## Reporting back

One line per file: `original-filename · NN KB · <path>`, then `Read` it. Don't paste curl output into chat.

## Failure modes

| Symptom | Cause | Fix |
|--|--|--|
| `401 Unauthorized` on any endpoint | netrc missing, wrong creds, or scoped (Bearer-only) token in netrc | Tell the user; setup is handled out of band — don't try to repair it |
| `403 Forbidden` on a specific attachment | netrc user lacks issue access | Confirm the issue is accessible to that account |
| `404 Not Found` | Wrong/stale ID (re-uploads change IDs) | Re-fetch issue metadata |
| HTML body instead of file | Auth redirected to login | netrc misconfigured — surface to user |
| Empty file | Transient server issue | Retry once, then surface |

## Notes

- Use the **site URL** (`{ORG_URL}.atlassian.net/rest/api/3/...`), not the `api.atlassian.com/ex/jira/<cloudId>/...` form. The latter is OAuth-only (used by the MCP); netrc Basic auth only works against the site URL.
- `/rest/api/3/attachment/content/{id}` 302-redirects to a signed Atlassian URL — keep `-L`.
- Download only. Uploading/deleting attachments is out of scope.
