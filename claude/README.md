# Candor Finance

“How much can I put toward my credit cards each month and still save for a
home?” Ask Claude with Candor. Claude can use your income, bills, and
spending to build a budget for both goals. Candor saves the plan, checks
your progress, and shows which records explain a change.

**[Start free](https://app.candor.money/signup)** ·
[See how it works](https://candor.money) ·
[Security](https://candor.money/security)

## What you can ask Claude

- Help me pay off my credit cards.
- Where does my money go each month?
- How much of my portfolio depends on one company?

## Personal and Candor Wealth

Start with statements or exports. The Personal plan keeps US bank, card,
loan, and investment accounts up to date with read-only connections.
Candor reviews your records between chats to catch rising bills, duplicate
charges, idle cash, and goals falling behind.

Candor Wealth adds portfolio look-through, federal and state tax projections,
withholding checks on pay and stock vests, and retirement planning. To check
your exposure to one company, Claude combines direct shares with holdings
inside covered ETFs and mutual funds. You see the holdings dates and which
funds Claude could not check.

Candor does not give investment recommendations, execute trades, or move money.
Candor is not a licensed financial advisor, and what Claude tells you with it is not professional financial, investment, tax, or legal advice.

## Add Candor to Claude

In Claude Code, run the following command.

```text
/plugin install candor-finance --marketplace candorsystems/candor-finance
```

In Claude, install this plugin, sign in to Candor or create an account when
prompted, approve Claude's access, and ask about your money. The setup guide is
at [candor.money/connect/claude](https://candor.money/connect/claude).

## What stays true

- **Financial connections are read-only.** Candor cannot move money, execute
  trades, or change anything at a financial institution. Any budget, goal,
  category, or note change Claude makes stays inside your private
  Candor workspace.
- **Figures come from your records.** Candor calculates totals, budgets, debt
  payoff timelines, and goal paces from your accounts instead of guessing.
- **Every action is logged with its reason.** You can see what Claude
  read or changed in your workspace history, and your saved plans and decisions
  carry forward across conversations.
- **Your data is not sold or used to train models.** No ads. See
  [Privacy](https://candor.money/privacy).

## What this plugin runs and sends

- **No hooks, commands, agents, or background processes.** The plugin adds
  skills and one MCP server, nothing else.
- **Skills are instructions.** Each skill is Markdown, with no scripts.
- **One MCP server, Candor's own.** It is the hosted server at
  `https://api.candor.money/mcp`, which Claude authorizes with OAuth. Through it
  Claude reads and saves your Candor workspace. It cannot move money or change
  anything at a financial institution.
- **Two non-secret headers.** Requests to that server carry
  `Candor-Agent-Package-Version` and, where the host supports it,
  `Candor-Agent-Package-Route`, naming the package version and where it
  was installed from. Neither holds a credential or personal data.
- **No local secrets.** The plugin reads no environment variables,
  credentials, or local files.

## Support

Manage your Candor account and subscription at
[app.candor.money](https://app.candor.money). When Candor gives Claude a
secure account link, it explains the required step and opens that exact page.

- [Support](https://candor.money/support)
- [Privacy](https://candor.money/privacy)
- [Terms](https://candor.money/terms)

Copyright 2026 Candor Systems, Inc. All rights reserved. See [LICENSE](LICENSE).
