---
name: linear
description: Interact with Linear (project management) - fetch issues, create tickets, and manage your workspace.
metadata: {"openclaw":{"emoji":"📋","homepage":"https://linear.app","requires":{"bins":["curl"],"env":["LINEAR_API_KEY"]},"primaryEnv":"LINEAR_API_KEY"}}
---

# Linear Skill

Use this skill to interact with your Linear workspace.

## Get your issues
Tool: exec

```bash
curl -s -X POST "https://api.linear.app/graphql" \
  -H "Authorization: ${LINEAR_API_KEY}" \
  -H "Content-Type: application/json" \
  -d '{"query": "query { issues(filter: { assignee: { email: { eq: \"YOUR_EMAIL\" } } }) { nodes { id title identifier state { name } priorityLabel createdAt } } }"}'
```

## Get workspace teams
Tool: exec

```bash
curl -s -X POST "https://api.linear.app/graphql" \
  -H "Authorization: ${LINEAR_API_KEY}" \
  -H "Content-Type: application/json" \
  -d '{"query": "query { teams { nodes { id name key } } }"}'
```

## Create an issue
Tool: exec

```bash
curl -s -X POST "https://api.linear.app/graphql" \
  -H "Authorization: ${LINEAR_API_KEY}" \
  -H "Content-Type: application/json" \
  -d '{
    "query": "mutation IssueCreate($input: IssueCreateInput!) { issueCreate(input: $input) { success issue { id identifier title url } } }",
    "variables": {
      "input": {
        "title": "ISSUE_TITLE",
        "description": "ISSUE_DESCRIPTION",
        "teamId": "TEAM_ID"
      }
    }
  }'
```

## Get current user info
Tool: exec

```bash
curl -s -X POST "https://api.linear.app/graphql" \
  -H "Authorization: ${LINEAR_API_KEY}" \
  -H "Content-Type: application/json" \
  -d '{"query": "query { viewer { id name email } }"}'
```