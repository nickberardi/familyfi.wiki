# Cloud assistants

A **cloud assistant** is an AI assistant that runs on its maker's servers rather than on your computer. It reaches FamilyFi over the internet through a **custom connector**: a remote MCP server you add by its address. FamilyFi's screens say "cloud assistant" instead of naming each product, and this page keeps the list.

Any cloud assistant that can add a remote MCP server by URL and sign in to it in your browser (OAuth) can connect. FamilyFi gives every one the same tools and limits. A new assistant that works this way needs nothing from FamilyFi.

**Not a cloud assistant:** apps that run FamilyFi's MCP server on a computer at home, such as Claude Desktop with the FamilyFi extension, Claude Code, Codex or Grok Build. They connect on your home network with the **Prompt** from **Connect an agent**, and can use **Full access**.

## Supported cloud assistants

| Assistant | Where you add FamilyFi |
| --- | --- |
| **Claude** (claude.ai and the Claude apps) | **Settings → Connectors → Add custom connector** |
| **Claude Duet** | The connectors on your Claude account. Add FamilyFi as for **Claude**. |
| **ChatGPT** | **Settings → Apps & Connectors**, with developer mode on |
| **ChatGPT Dot** | The custom connectors on your ChatGPT account. Add FamilyFi as for **ChatGPT**. |
| **Grok** (grok.com and the Grok apps) | [grok.com/connectors](https://grok.com/connectors) → **New Connector → Custom** |
| **Grok Bot** | Desktop app → **Connect apps → Add a custom connector** |

Each assistant's plan decides whether you can add custom connectors. Some allow only a few, or none on a free plan.

Using one that isn't listed? If it can add a remote MCP server by address, try it the same way, and [tell us](https://github.com/nickberardi/familyfi/issues) so we can add it here.

## Connect one

1. Turn on [Remote access](Phone-and-Watch-app). Cloud assistants connect from the internet, so FamilyFi needs an address they can reach: a Quick tunnel, Cloudflare (Automatic or Advanced) or My domain. Tailscale can't be reached from their cloud. If your Advanced address is protected with Cloudflare Access, first set up [Cloud assistants through Cloudflare Access](Assistants-through-Cloudflare-Access).
2. On **Pair Device**, select **Connect an agent**, choose **Rules only** or **Read only**, and continue. **Full access** works on your home network only.
3. Copy the **MCP address** the sheet shows, such as `https://familyfi.example.com/api/v1/mcp`.
4. Add it as a custom connector named `FamilyFi`, where the table above says. Details for each assistant follow below.
5. Select **Connect** and sign in when a page opens in your browser:
   - On most addresses, it's FamilyFi's own page. Paste the **Prompt** or the pairing code there.
   - Through Cloudflare Access, it's Cloudflare's sign-in. Afterwards, paste the **Prompt** into a chat so the assistant can connect.
6. FamilyFi's sheet changes to **Agent connected**. The code works once and expires after 15 minutes.

### Claude and Claude Duet

**Settings → Connectors → Add custom connector**. Name it `FamilyFi`, paste the MCP address, and select **Add**, then **Connect**. Claude Duet uses the connectors on your Claude account, so add FamilyFi there once.

### ChatGPT and ChatGPT Dot

**Settings → Apps & Connectors**. Turn on developer mode under **Advanced settings** if your plan needs it, then **Create**. Name it `FamilyFi`, paste the MCP address, choose **OAuth** for authentication, and create it. ChatGPT Dot uses the custom connectors on your ChatGPT account. Custom connectors may only be available on the ChatGPT website, not the mobile apps.

### Grok

Go to [grok.com/connectors](https://grok.com/connectors), select **New Connector**, then **Custom**, and paste the MCP address. On Grok Business or Enterprise, a team admin first adds it in the xAI console: **Grok Business → Connectors → Add Connector → Other**.

### Grok Bot

In the Grok Bot desktop app, select **Connect apps**, then **Add a custom connector** at the bottom. Name it `FamilyFi`, choose **Remote HTTPS** as the type, and paste the MCP address into **Server URL**. Leave **HTTP headers** and the OAuth **Client ID** empty. Select **Add plugin**, then **Authorize** when Grok Bot asks, and finish signing in within about 10 minutes. If your team admin's MCP policy blocks the address, Grok Bot can't save it.

Grok and Grok Bot are separate. A connector added on grok.com doesn't appear in Grok Bot, or the other way round.

## What a cloud assistant can do

It acts as the adult who connected it, within the scope you chose:

- **Rules only**: read the household, block and unblock, pause, and allow or switch rules.
- **Read only**: read groups, rules, devices and sync status.

It never sees your password, can't use **Full access**, and can never change accounts, gateway settings, remote access or paired devices. It's listed under **Paired devices** on **Pair Device**, where **Revoke** cuts it off at once.

---

**See also:** [Cloud assistants through Cloudflare Access](Assistants-through-Cloudflare-Access) · [Phone and Watch app: AI agents](Phone-and-Watch-app#ai-agents)
