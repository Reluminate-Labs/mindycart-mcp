# MindyCart MCP server

[![MindyCart MCP connector](https://glama.ai/mcp/connectors/com.mindycart.mcp/mindy-cart/badges/score.svg)](https://glama.ai/mcp/connectors/com.mindycart.mcp/mindy-cart)

**MindyCart is an AI meal planner for Walmart and Kroger. Mindy plans your week of dinners to your exact preferences, then fills your Walmart or Kroger grocery cart in about 3 to 5 minutes.**

This is MindyCart's remote MCP server. Connect it to Claude, ChatGPT or another AI assistant, and plan your week of meals and your Walmart or Kroger grocery list from the chat you already use.

- **Server URL:** `https://mcp.mindycart.com/mcp`
- **Transport:** Streamable HTTP (remote; nothing to install)
- **Auth:** OAuth 2.1 with dynamic client registration. You sign in with your MindyCart account and click Allow.
- **Requires:** a MindyCart membership or free trial (14 days free, then $19/month). [Start at mindycart.com](https://mindycart.com/signup).
- **Setup guide:** [mindycart.com/ai-assistants](https://mindycart.com/ai-assistants)

This repository holds the listing details only. The server is hosted by MindyCart; its source code is not public.

## What your assistant can do

| Ask for | What MindyCart does |
| --- | --- |
| Plan the week | Adds, swaps and removes dinners, from MindyCart's recipe catalog or a dish you name, for which Mindy finds a real recipe online. |
| Add groceries | Adds one-off items to this week's list. For Walmart shoppers it finds products at your store, ranked for your household; for Kroger shoppers it adds the item by name and Mindy picks the product at your store when the plan is locked in. |
| Keep staples | Saves things you buy on a schedule, like milk every week, so they come back when they're due. |
| Remember preferences | Saves dietary needs, dislikes, brands and household size for every plan after this one. |
| Show what's planned | Reads back this week's meals, the list and any recipe word for word with its source link. |
| Lock in the plan | Locks the meals in once you say yes. After that, meals can't change, only the list. |

Then you tap Start Shopping in the MindyCart app. Mindy shops your Walmart or Kroger store the way you would: the package size that covers the recipe, your brands and the best price per unit, with a substitute that fits the recipe when something is out of stock. Your cart is filled and you check out with Walmart or Kroger yourself. No assistant ever sees your store login or payment details.

## Connect

**Claude** (any plan; Free allows one custom connector): Customize > Connectors > Add custom connector. Name it MindyCart, paste `https://mcp.mindycart.com/mcp`, keep the detected OAuth settings, then sign in and click Allow.

**ChatGPT** (Business, Enterprise or Edu, on the web): Plugins > Add custom MCP server, enter the URL, choose OAuth, then sign in with your MindyCart login.

**Other clients:** any client that supports remote MCP servers over HTTP with OAuth 2.1 sign-in can connect with the URL above.

Full steps and troubleshooting: [mindycart.com/ai-assistants](https://mindycart.com/ai-assistants).

## Limits

- Walmart and Kroger stores in the US (Kroger includes its family of stores, such as Ralphs, Smith's, Fry's and King Soopers), at the store saved in your MindyCart account.
- It doesn't start the shopping or pay. You start shopping in the app and check out with Walmart or Kroger yourself.
- No prices while you plan. Your store shows your exact total at checkout.

## Support

[mindycart.com/help](https://mindycart.com/help) · Made by Reluminate Labs LLC · [Privacy](https://mindycart.com/privacy)
