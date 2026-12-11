---
name: com-reqbeat-hiring-signals
description: Find companies hiring for a role and geo, qualify them, and watch them for changes.
---

# Reqbeat Hiring Signals

Find companies hiring for a role and geo, qualify them, and watch them for changes.

## When to use this skill

Use it when the question is about **who is hiring**: sourcing companies by role and location, checking whether a
named company is hiring, or watching a company for a change in its hiring. It answers from job postings collected off
employers' own applicant-tracking systems, so the unit of truth is an open requisition, not a profile or a press mention.

## Try it before connecting anything

One `GET`, no key, real rows off the live index:

```bash
curl -s 'https://api.reqbeat.com/v1/sandbox/reqs/search?q=backend+engineer&geo=United+States'
```

Parameters: `q` (free text over the posting title), `geo` (country), `since` (ISO-8601 lower bound on first-seen),
`limit`. The sandbox serves one page of at most 25 companies; connect below to page further.

## Connect

`https://mcp.reqbeat.com/mcp` v1.1.5 over streamable-http:

```json
{
  "mcpServers": {
    "com-reqbeat-hiring-signals": {
      "url": "https://mcp.reqbeat.com/mcp"
    }
  }
}
```

X-API-Key header; keyless demo mode.

## Tools

- `is_hiring`
- `get_open_reqs`
- `hiring_pulse`
- `who_is_hiring_for`
- `search_jobs`
- `get_role`
- `find_qualified_reqs`
- `pre_action_brief`
- `get_changes`
- `find_company`
- `register_webhook`
- `watch_company`
- `list_watches`
- `cancel_watch`
- `write_outcome`
- `get_skill_demand`
- `top_skills`

Call `tools/list` after connecting for each tool's current description and input schema. They are served live and are
deliberately not transcribed here: this file is installed, not fetched.
