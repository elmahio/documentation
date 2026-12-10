---
title: Set Up MCP Server
description: Learn how to connect your AI assistants to elmah.io using the Model Context Protocol (MCP) to debug production issues faster.
---

# Set Up MCP Server

[TOC]

The [elmah.io MCP server](https://mcp.elmah.io/) allows AI assistants to interact directly with your error logs, deployments, and organization statistics. By connecting your AI tools to elmah.io, you can debug production issues, analyze trends, and monitor your organization's health using natural language.

The MCP Server is available on the following URL:

```
https://mcp.elmah.io/mcp
```

!!! note
    Using Claude Code, Cursor or ChatGPT? The [elmah.io AI Plugin](/elmah-io-ai-plugin/) installs this MCP server together with a set of prebuilt skills (and a background monitoring agent in Claude Code and Cursor), so you don't have to write your own prompts.

!!! note
    This page is about connecting AI tools to elmah.io. If you host an MCP server and want elmah.io to monitor it, see [Monitor MCP Servers with Uptime Checks](/monitor-mcp-servers-with-uptime-checks/).

## MCP Authentication

The elmah.io MCP server uses **OAuth2** to securely authorize your AI client. The authentication steps will vary from client to client, but all end up in a pop-up where you need to sign into elmah.io using either a username/password or with a social provider. Once signed in, a token will be generated for the MCP. The token is valid for 30 days. After the 30 days, your assistant will report an unauthorized error and you will need to re-authenticate.

If you need to call the MCP server from a script, CI/CD pipeline, or other automated context where browser sign-in is not practical, you can use an API key as a Bearer token instead. See [Call MCP Server Using an API Key](/call-mcp-server-using-api-key/) for details.

## Setting up the MCP server in client

The elmah.io MCP server should be supported in all clients offering the OAuth flow. This documentation cover installation steps for a range of popular clients:

<div class="guides-boxes row">
    <div class="guide-col col-4 col-sm-3 col-md-4 col-lg-3 col-xl-2">
        <a href="/add-mcp-server-to-antigravity/" title="Antigravity">
            <div class="guide-box">
                <div class="guide-image">
                    <img class="no-lightbox" src="/./assets/img/guides/antigravity.png" alt="Antigravity" />
                </div>
                <div class="guide-title">Antigravity</div>
            </div>
        </a>
    </div>
    <div class="guide-col col-4 col-sm-3 col-md-4 col-lg-3 col-xl-2">
        <a href="/add-mcp-server-to-claude-code/" title="Claude Code">
            <div class="guide-box">
                <div class="guide-image">
                    <img class="no-lightbox" src="/./assets/img/guides/claude-code.png" alt="Claude Code" />
                </div>
                <div class="guide-title">Claude Code</div>
            </div>
        </a>
    </div>
    <div class="guide-col col-4 col-sm-3 col-md-4 col-lg-3 col-xl-2">
        <a href="/add-mcp-server-to-claude-desktop/" title="Claude Desktop">
            <div class="guide-box">
                <div class="guide-image">
                    <img class="no-lightbox" src="/./assets/img/guides/claude.png" alt="Claude Desktop" />
                </div>
                <div class="guide-title">Claude Desktop</div>
            </div>
        </a>
    </div>
    <div class="guide-col col-4 col-sm-3 col-md-4 col-lg-3 col-xl-2">
        <a href="/add-mcp-server-to-chatgpt/" title="ChatGPT">
            <div class="guide-box">
                <div class="guide-image">
                    <img class="no-lightbox" src="/./assets/img/guides/chatgpt.png" alt="ChatGPT" />
                </div>
                <div class="guide-title">ChatGPT</div>
            </div>
        </a>
    </div>
    <div class="guide-col col-4 col-sm-3 col-md-4 col-lg-3 col-xl-2">
        <a href="/add-mcp-server-to-codex/" title="Codex">
            <div class="guide-box">
                <div class="guide-image">
                    <img class="no-lightbox" src="/./assets/img/guides/codex.png" alt="Codex" />
                </div>
                <div class="guide-title">Codex</div>
            </div>
        </a>
    </div>
    <div class="guide-col col-4 col-sm-3 col-md-4 col-lg-3 col-xl-2">
        <a href="/add-mcp-server-to-cursor-ai/" title="Cursor AI">
            <div class="guide-box">
                <div class="guide-image">
                    <img class="no-lightbox" src="/./assets/img/guides/cursor.png" alt="Cursor AI" />
                </div>
                <div class="guide-title">Cursor AI</div>
            </div>
        </a>
    </div>
    <div class="guide-col col-4 col-sm-3 col-md-4 col-lg-3 col-xl-2">
        <a href="/add-mcp-server-to-perplexity-ai/" title="Perplexity AI">
            <div class="guide-box">
                <div class="guide-image">
                    <img class="no-lightbox" src="/./assets/img/guides/perplexity.png" alt="Perplexity AI" />
                </div>
                <div class="guide-title">Perplexity AI</div>
            </div>
        </a>
    </div>
    <div class="guide-col col-4 col-sm-3 col-md-4 col-lg-3 col-xl-2">
        <a href="/add-mcp-server-to-visual-studio/" title="Visual Studio">
            <div class="guide-box">
                <div class="guide-image">
                    <img class="no-lightbox" src="/./assets/img/guides/visual-studio.png" alt="Visual Studio" />
                </div>
                <div class="guide-title">Visual Studio</div>
            </div>
        </a>
    </div>
    <div class="guide-col col-4 col-sm-3 col-md-4 col-lg-3 col-xl-2">
        <a href="/add-mcp-server-to-vs-code/" title="VS Code">
            <div class="guide-box">
                <div class="guide-image">
                    <img class="no-lightbox" src="/./assets/img/guides/vs-code.png" alt="VS Code" />
                </div>
                <div class="guide-title">VS Code</div>
            </div>
        </a>
    </div>
</div>

## Available tools

The elmah.io MCP server exposes the following tools to AI assistants:

The Read column marks tools that return data from elmah.io. The Write column marks tools that change data. A tool that does both, like `messages_bot_by_query`, which reports what it matched, has a check mark in both columns.

The API key permission column shows what an [API key](/call-mcp-server-using-api-key/) needs to call the tool. When you sign in with OAuth, the permissions of your user account apply instead.

| Tool | Read | Write | API key permission | Description |
| --- | :---: | :---: | --- | --- |
| `users_get_current` | ✔️ |  | `organization_read` | Fetch the current user details. |
| `system_get_context` | ✔️ |  | None | Get system information like current date and time. Useful when calculating time intervals. |
| `organizations_list` | ✔️ |  | `organization_read` | Get a list of all organizations that the current user is a part of. When authenticated as an organization, the current organization is returned. |
| `organizations_get_details` | ✔️ |  | `organization_read` | Get detailed information about an organization including configuration, subscription, usage statistics, and more. |
| `logs_list` | ✔️ |  | `logs_read` | Get a list of logs that the current user has access to. |
| `logs_get_details` | ✔️ |  | `logs_read` | Get detailed configuration and metadata for a specific log. |
| `messages_get` | ✔️ |  | `messages_read` | Fetch a single log message by ID. Includes full details like stack trace and metadata. |
| `messages_list_recent` | ✔️ |  | `messages_read` | List the most recent log messages for a specific log. |
| `messages_list_frequent` | ✔️ |  | `messages_read` | Identify the most frequent/common error groups in a log. Great for finding 'noisy' bugs. |
| `messages_count` | ✔️ |  | `messages_read` | Count the number of log messages based on severity and timeframe. |
| `messages_histogram` | ✔️ |  | `messages_read` | Count messages per hour, day or week to see when errors started, spiked or stopped. |
| `messages_hide` |  | ✔️ | `messages_write` | Hide a log message by ID. Only call this when the user has explicitly asked to hide this message, never speculatively while just investigating errors. Optionally hides every other message with the same grouping hash. |
| `messages_unhide` |  | ✔️ | `messages_write` | Unhide a previously hidden log message by ID, the opposite of `messages_hide`. Only call this when the user has explicitly asked to unhide this message, never speculatively while just investigating errors. Optionally unhides every other message with the same grouping hash. |
| `messages_fix` |  | ✔️ | `messages_write` | Mark a log message as fixed by ID. Only call this when the user has explicitly asked to mark this error as fixed, never speculatively while just investigating errors. Optionally marks every other message with the same grouping hash as fixed. |
| `messages_open` |  | ✔️ | `messages_write` | Reopen a fixed log message by ID, the opposite of `messages_fix`. Only call this when the user has explicitly asked to reopen this message, never speculatively while just investigating errors. Optionally opens every other message with the same grouping hash. |
| `messages_bot` |  | ✔️ | `messages_write` | Mark one or more log messages as bot-generated by ID (1-500 per call). Only call this when the user has explicitly approved marking these specific messages as bot traffic, never speculatively while just investigating. |
| `messages_unbot` |  | ✔️ | `messages_write` | Unmark one or more log messages as bot-generated by ID, the opposite of `messages_bot`. Only call this when the user has explicitly asked to undo a bot marking. |
| `messages_bot_by_query` | ✔️ | ✔️ | `messages_read` and `messages_write` | Mark every message matching a query as bot-generated, without passing message IDs. Use it instead of `messages_bot` when a whole group, such as all requests from one client IP, should be marked. Only call this when the user has explicitly approved marking the messages the filter matches as bot traffic. Requires a `severity` and a non-empty `query` that is not a match-all. Messages already marked as bot are skipped. At most `maxMessages` messages are updated per call (default 10,000, maximum 50,000). If more match, `capped` is true and the call can be repeated. |
| `messages_unbot_by_query` | ✔️ | ✔️ | `messages_read` and `messages_write` | Unmark every message matching a query as bot-generated, the opposite of `messages_bot_by_query`. Only call this when the user has explicitly asked to undo a bot marking. |
| `deployments_list` | ✔️ |  | `deployments_read`, plus `messages_read` when `includeLogMessageMetrics` is true | List recent deployments for a log. A deployment represents a release of the software. |
| `uptime_list` | ✔️ |  | `uptimechecks_read` | Get a list of all uptime checks for a log, including their current status and 24h up/down percentage. |
| `uptime_get_details` | ✔️ |  | `uptimechecks_read` | Fetch the latest real-time results for a specific uptime check, including regional performance metrics. |
| `heartbeats_list` | ✔️ |  | `heartbeats_read` | Get a list of all heartbeats configured for a log, including their current status. |
| `heartbeats_get_details` | ✔️ |  | `heartbeats_read` | Get detailed information and recent check-in history for a specific heartbeat. |
| `recommendations_list` | ✔️ |  | `logs_read` for a log, `organization_read` for an organization | Get a list of recommendations for a log or an organization. Recommendations are automated suggestions for improving error monitoring setup, security, and configuration. Does not include the description and suggestions fields; call `recommendations_get_details` for those. Specify exactly one of logId or organizationId. |
| `recommendations_get_details` | ✔️ |  | `logs_read` for a log, `organization_read` for an organization | Get details about a single recommendation for a log or an organization. Specify exactly one of logId or organizationId. |

### Interactive tools

Some tools return a view that the AI client displays in the conversation, next to the result itself. The views are built with MCP Apps, which needs support from the AI client. Claude Desktop supports it. Clients without support get the result as plain text.

| Tool | Read | Write | API key permission | Description |
| --- | :---: | :---: | --- | --- |
| `stacktrace_render` |  |  | None | Show a .NET or JavaScript stack trace as a formatted and syntax highlighted view. Takes the stack trace as text, plus an optional `language` (`Auto`, `DotNet`, or `JavaScript`). Works on any stack trace, not only ones logged to elmah.io, and doesn't look anything up in your logs. |
| `messages_view` | ✔️ |  | `messages_read` | Show a single log message as a details view like the one on the elmah.io dashboard, with title, time, severity, URL, host, user, client IP and the stack trace. |

`stacktrace_render` has no check mark in either column. It only formats the text it is given and doesn't touch your elmah.io data.
