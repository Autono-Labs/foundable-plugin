# Foundable

Plugin that connects Grok Bot and Grok Build to [Foundable](https://foundable.com), where Ted, your AI employee, builds and
runs your business with you: your website, email and social posts. It uses Foundable's own remote
[Model Context Protocol](https://modelcontextprotocol.io/) server.

Give Ted work, see how your business is doing and what he's done, and decide what's waiting for your OK.

## Install

- **Grok Bot:** open **Connect apps**, search for **Foundable** and add it, then log in to Foundable when asked.
- **Grok Build:** open **Customize** in the sidebar, find **Foundable**, choose **Install** and log in to Foundable when
  asked.

You need a Foundable account. Each message to Ted draws on the weekly usage of the business owner's Foundable plan, and
reading what he's done, what's waiting and your business's numbers draws on none.

## MCP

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

Auth is OAuth 2.0 with PKCE. The app signs in with the client document it publishes, so the sign-in screen names it, and
you log in to Foundable. There's no API key or client ID to configure.

## What you can ask

- "Ask Ted to update our opening hours on the website."
- "How many visitors and sales did my business get in the last 30 days?"
- "What has Ted done for my business this week?"
- "What's waiting for my OK in Foundable?"
- "Tell Ted we're closed on Sundays from now on."

Some things only happen in Foundable itself: refunds, purchases, team changes, deleting a business, and approving changes in
your connected apps. See [using Ted from an AI assistant](https://docs.foundable.com/ted/ai-assistants).

## Support and privacy

- Support: [foundable.com/contact](https://foundable.com/contact)
- Privacy policy: [foundable.com/privacy](https://foundable.com/privacy)
- Terms: [foundable.com/terms](https://foundable.com/terms)
