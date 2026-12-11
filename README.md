# Foundable

Official [Foundable](https://foundable.com) plugin and remote [Model Context Protocol (MCP)](https://modelcontextprotocol.io/) server for **ChatGPT, Claude, Grok (Grok Bot & Grok Build), Muse, Cursor, and any MCP-compatible client**.

Foundable is the platform where your business runs on its own. **Ted, your AI employee**, runs every part of your business for you end to end in the background while you see everything he is doing and thinking, handling your business launch, payments with a **0% Foundable sales cut**, email, phone, social media, videos, and ads.

Connect your AI assistant or editor to give Ted work, check your business numbers and what he has done, and approve what is waiting for your OK.

## Remote MCP server

```json
{
  "mcpServers": {
    "foundable": {
      "type": "http",
      "url": "https://mcp.foundable.com/api/mcp"
    }
  }
}
```

- **Endpoint:** `https://mcp.foundable.com/api/mcp`
- **Authentication:** OAuth 2.0 with PKCE, no API key needed. Sign in with your Foundable account when prompted.

## Connect your client

- **ChatGPT, Claude, Grok, and Muse:** In Foundable, open **Settings → Integrations → AI assistants**, pick your assistant, and follow the guided setup prompt. See the [AI assistants setup guide](https://docs.foundable.com/ted/ai-assistants) for plan requirements and step-by-step details.
- **Grok Bot:** Open **Connect apps**, search for **Foundable**, add it, and sign in to Foundable when asked.
- **Grok Build:** Open **Customize** in the sidebar, find **Foundable**, choose **Install**, and sign in to Foundable when asked.
- **Cursor and other MCP clients:** Install this plugin or add the `mcpServers` block above to your MCP configuration, then complete the OAuth 2.0 sign-in in your browser.

You need a Foundable account. Messages that give Ted work draw on the weekly usage of the business owner's Foundable plan (see [plans and pricing](https://foundable.com/pricing)); reading what Ted has done, what is waiting, and your business's numbers draws on none.

## What you can ask

- "Ask Ted to update our opening hours on the website."
- "How many visitors and sales did my business get in the last 30 days?"
- "What has Ted done for my business this week?"
- "What's waiting for my OK in Foundable?"
- "Tell Ted we're closed on Sundays from now on."

Some actions only happen inside Foundable itself: refunds, purchases, team changes, deleting a business, and approving changes in connected apps. See [using Ted from an AI assistant](https://docs.foundable.com/ted/ai-assistants).

## Links and support

- Website: [foundable.com](https://foundable.com)
- Pricing: [foundable.com/pricing](https://foundable.com/pricing)
- Documentation: [docs.foundable.com/ted/ai-assistants](https://docs.foundable.com/ted/ai-assistants)
- Support: [foundable.com/contact](https://foundable.com/contact)
- Privacy policy: [foundable.com/privacy](https://foundable.com/privacy)
- Terms: [foundable.com/terms](https://foundable.com/terms)
- Glama MCP Connector: [glama.ai/mcp/connectors/io.github.Autono-Labs/foundable](https://glama.ai/mcp/connectors/io.github.Autono-Labs/foundable)
- Developer Hub: [autono-labs.github.io/mcp/](https://autono-labs.github.io/mcp/)
- Free AI Visibility Checker: [foundable.com/aeo](https://foundable.com/aeo)
