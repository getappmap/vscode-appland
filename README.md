[![GitHub Stars](https://img.shields.io/github/stars/getappmap/vscode-appland?style=social)](https://github.com/getappmap/vscode-appland)
[![Slack](https://img.shields.io/badge/Slack-Join%20the%20community-green)](https://appmap.io/slack)

# AppMap for Visual Studio Code

> ### Enterprise users
>
> If your company installs AppMap for you, some settings are already set by an administrator. Before
> you install AppMap or change a setting, ask your AppMap administrator, or read your company's own
> setup documentation, for example in Confluence.

### See, review and fix code behavior before you ship it

**Behavioral context for coding agents. Pictures and videos for you.**

AI can write a change that passes unit tests and looks reasonable in a diff, yet behaves differently when the application runs. AppMap records actual calls, database queries, HTTP requests and exceptions, giving your coding agent evidence to investigate a change and giving you diagrams to understand what happened before you merge it.

![Dependency map of a running application: services, code, and SQL, and how they connect](https://github.com/getappmap/vscode-appland/blob/master/images/dependency-map.webp?raw=true)

## Give your coding agent runtime evidence

Ask your agent to exercise the application, add integration tests for important scenarios, compare recorded behavior and investigate unexpected changes. Review the evidence for API changes, SQL impact, performance problems and unintended side effects; ask your agent to fix a finding and record the scenario again. The extension lets you explore recordings and navigate the corresponding code in your editor.

![A behavioral review of the working tree against the baseline: one medium finding, fixed during review, one trace changed](https://github.com/getappmap/vscode-appland/blob/master/images/behavioral-review-card.png?raw=true)

*A real behavioral review: a finding was fixed and the changed behavior re-recorded during review.*

## Keep what you learned with the code

Commit curated, sanitized Gold Traces alongside your code in `gold_traces/`. Developers and agents can start with a shared record of approved behavior, compare a proposed change with that baseline, and update it as the team accepts new behavior. See [Gold Traces](https://appmap.io/architecture).

<img src="https://github.com/getappmap/vscode-appland/blob/master/images/gold-traces-workflow.png?raw=true" alt="Coding agents work the branches. The Gold Traces live on main. Every change is compared against the baseline, and the baseline advances after the merge." width="420">

![Record locally, commit the key traces, agents query over MCP, compare at review, and the baseline advances after the merge](https://github.com/getappmap/vscode-appland/blob/master/images/gold-traces-lifecycle.png?raw=true)

## Set up AppMap for your coding agent

The extension installs and updates the AppMap command-line tools and indexes recordings locally. It is a convenient way to set up AppMap for agentic development as well as to explore behavior in Visual Studio Code.

Install the [AppMap extension](https://marketplace.visualstudio.com/items?itemName=appland.appmap) and open your project. Sign in with your email address, GitHub or GitLab, or follow your enterprise administrator's setup instructions. AppMap installs and updates the released skills for Claude Code and GitHub Copilot by default, linking them into `~/.claude/skills` and `~/.agents/skills`. Use `appMap.skills.install` and `appMap.skills.directories` to control this. The extension also adds missing AppMap MCP server entries to `.vscode/mcp.json` without replacing existing entries; use **AppMap: Toggle Automatic MCP Configuration** to manage that per repository.

With recording configured, run your tests or exercise the app ([recording guide](https://appmap.io/docs/get-started-with-appmap/making-appmap-data.html)). The [AppMap skills](https://github.com/getappmap/skills) guide your agent through recording, configuring what is recorded, maintaining Gold Traces, behavioral review and drawing sequence diagrams. Ask your agent: **Set up AppMap for this repository, record an integration scenario, and show me how the application behaves.**

To connect a separate MCP client, see the [MCP reference](https://appmap.io/docs/reference/appmap-mcp.html). Prefer to work without an editor? Follow the [CLI quickstart](https://appmap.io/cli-quickstart). See the [AppMap website](https://appmap.io) for examples, diagrams and videos.

## Keep runtime evidence local

Recording, indexing and querying run in your development environment. AppMap has no cloud data plane for recordings. Gold Traces go where your repository goes; your coding agent's own data-handling policy still applies. Usage telemetry is separate. See [security and data handling](https://appmap.io/security-faq).

## Requirements

AppMap records Node.js, Java and Kotlin, Ruby, and Python, with .NET, React, Swift, and Go in
alpha. It works particularly well with web application frameworks such as Nest.js, Next.js,
Spring, Ruby on Rails, Django, and Flask.

Looking for support for your language or stack? New languages appear first on
[our GitHub](https://github.com/getappmap).

Refer to the [documentation](https://appmap.io/docs/appmap-docs.html) for the latest information on
supported languages, frameworks, and versions.

## Licensing and Security

[Open source MIT license](https://github.com/getappmap/vscode-appland/blob/master/LICENSE) |
[Terms and conditions](https://appmap.io/community/terms-and-conditions)

To learn more about the security of AppMap, and how your data is used, see the AppMap
[security disclosure](https://appmap.io/security).

AppMap is free for personal use. See [current pricing and support options](https://appmap.io/pricing) for organizations.

*Note: Navie is being deprecated in favor of AppMap skills for your preferred coding agent.*
