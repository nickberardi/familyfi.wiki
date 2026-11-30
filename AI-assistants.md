# AI assistants

An **AI assistant**, such as Claude or ChatGPT, runs on its maker's servers. It reaches FamilyFi over the internet through a **custom connector**: a remote MCP server you add by its address.

Any AI assistant that can add a remote MCP server by its address and sign in to it in your browser (OAuth) can connect, with the same tools and limits as the others.

AI agents that run FamilyFi's MCP server on a computer at home, such as Claude Desktop with the FamilyFi extension, Claude Code, Codex or Grok Build, connect on your home network instead, with the **Prompt** from **Connect an agent** on **Pair Agent**, and can use **Full access**.

## Supported AI assistants

| Assistant | Where you add FamilyFi |
| --- | --- |
| **Claude** (on the web and in the Claude apps) | **Settings → Connectors → Add custom connector** |
| **Claude Duet** | The connectors on your Claude account. Add FamilyFi as for **Claude**. |
| **ChatGPT** | **Settings → Apps & Connectors**, with developer mode on |
| **ChatGPT Dot** | The custom connectors on your ChatGPT account. Add FamilyFi as for **ChatGPT**. |
| **Grok** (grok.com and the Grok apps) | [grok.com/connectors](https://grok.com/connectors) → **New Connector → Custom** |
| **Grok Bot** | Desktop app → **Connect apps → Add a custom connector** |

Each assistant's plan decides whether you can add custom connectors. Some allow only a few, or none on a free plan.

If yours isn't listed and it can add a remote MCP server by address, try it the same way, and [tell us](https://github.com/nickberardi/familyfi/issues) so we can add it here.

## Connect one

1. Open FamilyFi in a browser at home and go to **Pair Agent**.
2. Under **Remote access for AI assistants**, choose how assistants reach FamilyFi from the internet:
   - **Same as devices**: the address your phones use, from **Remote access** on **Pair Device**. A Quick tunnel, Cloudflare (Automatic or Advanced) or My domain reachable from the internet works. A Quick tunnel's address changes when FamilyFi restarts, so after a restart you add the new MCP address to your assistant again. Tailscale, and My domain behind a VPN, can't be reached from an assistant's servers, and Cloudflare Access lets in only your paired phones.
   - **My domain**: an https address of its own that you publish, such as a reverse proxy, a port forward or Tailscale Funnel, pointed at FamilyFi's remote access port, `http://app:7002`. Type it in **Assistant address** and select **Use this address**. FamilyFi answers only the MCP address and its sign-in there.
   - **Cloudflare Access**: a second name on your own Cloudflare Tunnel, behind its own Access application. Follow [AI assistants through Cloudflare Access](Assistants-through-Cloudflare-Access).
   - **Off**: no assistant can connect from the internet. AI agents on a computer at home still connect.
3. Select **Connect an agent**, choose **Rules only** or **Read only**, and continue. **Full access** works on your home network only.
4. Copy the **MCP address** the sheet shows, such as `https://familyfi.example.com/api/v1/mcp`.
5. Add it as a custom connector named `FamilyFi`, where the table above says. Details for each assistant follow below.
6. Select **Connect** and sign in when a page opens in your browser:
   - On most addresses, it's FamilyFi's own page. Paste the **Prompt** or the pairing code there.
   - Through Cloudflare Access, it's Cloudflare's sign-in. Afterwards, paste the **Prompt** into a chat so the assistant can connect.
7. FamilyFi's sheet changes to **Agent connected**, and **Remote access for AI assistants** shows when an assistant last reached FamilyFi. The code works once and expires after 15 minutes.

### Claude and Claude Duet

**Settings → Connectors → Add custom connector**. Name it `FamilyFi`, paste the MCP address, and select **Add**, then **Connect**. Claude Duet uses the connectors on your Claude account, so add FamilyFi there once.

### ChatGPT and ChatGPT Dot

**Settings → Apps & Connectors**. Turn on developer mode under **Advanced settings** if your plan needs it, then **Create**. Name it `FamilyFi`, paste the MCP address, choose **OAuth** for authentication, and create it. ChatGPT Dot uses the custom connectors on your ChatGPT account. Custom connectors may only be available on the ChatGPT website, not the mobile apps.

### Grok

Go to [grok.com/connectors](https://grok.com/connectors), select **New Connector**, then **Custom**, and paste the MCP address. On Grok Business or Enterprise, a team admin first adds it in the xAI console: **Grok Business → Connectors → Add Connector → Other**.

### Grok Bot

In the Grok Bot desktop app, select **Connect apps**, then **Add a custom connector** at the bottom. Name it `FamilyFi`, choose **Remote HTTPS** as the type, and paste the MCP address into **Server URL**. Leave **HTTP headers** and the OAuth **Client ID** empty. Select **Add plugin**, then **Authorize** when Grok Bot asks, and finish signing in within about 10 minutes. If your team admin's MCP policy blocks the address, Grok Bot can't save it.

Grok and Grok Bot are separate. A connector added on grok.com doesn't appear in Grok Bot, or the other way round.

## What an AI assistant can do

It acts as the administrator who connected it, within the scope you chose:

- **Rules only**: read the household, block and unblock, pause, and allow or switch rules.
- **Read only**: read groups, rules, devices and sync status.

It never sees your password, can't use **Full access**, and can't change accounts, gateway settings, remote access or paired devices. It's listed under **Paired agents** on **Pair Agent**, where **Revoke** cuts it off at once.

---

**See also:** [AI assistants through Cloudflare Access](Assistants-through-Cloudflare-Access) · [Phone and Watch app: AI agents](Phone-and-Watch-app#ai-agents)
