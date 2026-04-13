# Cursor Atlassian Workflows

AI-assisted workflows, prompts, and tools for integrating Cursor with Jira and Confluence via the Model Context Protocol (MCP).

## Overview

This repository provides a comprehensive toolkit for teams using Cursor IDE with Atlassian products. It includes:

- **Prompt Templates** - Reusable prompts for common Jira/Confluence operations
- **Workflow Guides** - Step-by-step documentation for AI-assisted project management
- **Integration Guides** - Setup and configuration for MCP connections
- **Cursor Skills & Rules** - Configuration files for enhanced AI assistance

## Prerequisites

- [Cursor IDE](https://cursor.sh/) with MCP support
- Atlassian Cloud account (Jira and/or Confluence)
- API token for Atlassian authentication

## Quick Start

1. **Set up Atlassian MCP** - Follow the [Jira MCP Setup Guide](guides/setup/jira-mcp-setup.md)
2. **Browse Prompts** - Explore ready-to-use prompts in the `/prompts` directory
3. **Learn Workflows** - Check `/workflows` for end-to-end process documentation

## Directory Structure

```
├── prompts/
│   ├── jira/           # Jira-specific prompts (issues, epics, sprints)
│   ├── confluence/     # Confluence prompts (pages, spaces, comments)
│   └── combined/       # Cross-product workflow prompts
├── workflows/
│   ├── project-management/  # PM workflows (planning, reporting, analysis)
│   ├── development/         # Developer workflows (tickets, branches, PRs)
│   └── documentation/       # Doc workflows (specs, ADRs, meeting notes)
├── guides/
│   ├── setup/          # Installation and configuration guides
│   └── integration/    # Advanced integration patterns
├── skills/             # Cursor SKILL.md files for AI assistance
└── rules/              # Cursor RULE.md files for coding standards
```

## Workflows

### For Project Managers
- [Creating Jira Projects](workflows/project-management/creating-projects.md)
- [Epic to Stories Breakdown](workflows/project-management/epic-breakdown.md)
- [User Story Generation from Brainstorming](workflows/project-management/brainstorm-to-stories.md)
- [Story Curation and Refinement](workflows/project-management/story-curation.md)
- [PM Workflow Analysis](workflows/project-management/pm-analysis.md)

### For Developers
- [Creating Tickets from IDE](workflows/development/ticket-creation.md)
- [Ticket Transitions and Status Updates](workflows/development/ticket-transitions.md)
- [Specification Document Generation](workflows/documentation/spec-generation.md)

## Prompt Library

| Category | Description |
|----------|-------------|
| [Issue Creation](prompts/jira/issue-creation.md) | Bug reports, tasks, epics, subtasks |
| [Story Generation](prompts/jira/story-generation.md) | User stories, acceptance criteria |
| [Spec Writing](prompts/confluence/spec-writing.md) | Technical specs, ADRs, design docs |
| [Backlog Grooming](prompts/jira/backlog-grooming.md) | Prioritization, stale tickets, sprint planning |

## Integration with Atlassian MCP

This toolkit is designed to work with the [Atlassian Rovo MCP Server](https://github.com/atlassian/atlassian-mcp-server). Key capabilities:

- **Search** - Query Jira issues and Confluence pages using natural language
- **Create** - Generate issues, pages, and comments directly from Cursor
- **Update** - Transition tickets, edit content, add comments
- **Analyze** - Run JQL queries for project health and velocity reports

## Contributing

Contributions are welcome! Please see [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

## License

MIT License - See [LICENSE](LICENSE) for details.

## Related Resources

- [Atlassian MCP Server Documentation](https://support.atlassian.com/rovo/docs/getting-started-with-the-atlassian-remote-mcp-server/)
- [Cursor MCP Documentation](https://docs.cursor.com/context/model-context-protocol)
- [Model Context Protocol Specification](https://modelcontextprotocol.io/)

---

*Maintained as part of the [Atlassian MCP Jira Project](https://notaroo.atlassian.net/jira/software/projects/AM/boards/82)*
