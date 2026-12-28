# Marketplace information

## Listing

**Name:** Candor Finance

**Short description:** Ask your AI agent where your money goes, when you could pay off debt, and what you own across funds.

**Description:** Use ChatGPT, Claude, or the AI agent you already use to build a financial plan from your bank, card, loan, and investment records. Your agent can show where your money goes, build a budget for paying off credit cards and saving for a home, and track progress toward both goals. Candor saves your plan between chats and checks for rising bills, duplicate charges, idle cash, and goals falling behind. You can see the records behind each finding. With Candor Wealth, your agent can compare retirement dates, project taxes, and show how much of your portfolio depends on one company across direct shares and covered funds. You see the holdings dates and which funds are missing. Bank access is read-only. Changes to your plan stay in your private Candor workspace. Candor does not give investment recommendations, execute trades, or move money.

**Pricing:** Start with statements or exports. The Personal plan connects US banks, cards, and brokerages read-only so accounts update automatically. Candor Wealth adds portfolio look-through across direct shares and covered funds, tax projections, and retirement planning.

**Starter prompts:**

- Help me pay off my credit cards.
- Where does my money go each month?
- How much of my portfolio depends on one company?

## Service endpoints

- Remote MCP: https://api.candor.money/mcp
- Candor account: https://app.candor.money
- Documentation: https://candor.money/START.md
- Support: https://candor.money/support
- Privacy: https://candor.money/privacy
- Terms: https://candor.money/terms
- Security: https://candor.money/security

## Supported agents

- Agent Plugins 1.0.0 clients use the root `plugin.json`, `skills/`, and
  `mcp.json` portable package.
- OpenAI/ChatGPT and Claude use the authenticated remote MCP plus the included
  Candor skills. ChatGPT installs both from the Candor Finance listing
  in its plugin directory. Claude connects the tools from the Candor Finance
  listing in its connector directory on every plan and loads the skill
  separately. Claude on paid plans and Claude Code sync this repository as a
  plugin marketplace, which brings the tools and skill together.
- Grok Bot and other agents with their own computer fetch `skills/`
  and add the remote MCP server themselves.
- OpenClaw uses the root finance skill with native MCP and OAuth where its
  installed host supports them. Reuse a working CLI-managed installation, and
  keep in mind that the separate ClawHub projection remains CLI-backed while
  review is pending. On a shared host, configure per-user credential isolation
  before authorizing personal financial access.
- Hermes can install the root multi-file MCP-native skill directly from GitHub
  while a centralized listing is pending. A future ClawHub install uses the
  separate CLI-backed projection.

Use the harness's native setup first. A client registers itself. If an app
asks for a Client ID, leave it blank. Manual connection values are on
[Agent Connections](https://app.candor.money/agents).
[Email us](mailto:support@candor.money) if setup remains blocked.

Billing operations are not exposed to the model. A Candor account opens the
workspace without a plan. Connecting US accounts automatically requires the
Personal plan, and portfolio look-through, tax projections, and retirement
planning require Candor Wealth, both started on Candor's website. When a step
happens on the website, such as finishing sign-up or connecting a bank, Candor
returns the exact page to open.
