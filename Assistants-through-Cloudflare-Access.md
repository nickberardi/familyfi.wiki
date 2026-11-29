# AI assistants through Cloudflare Access

If your [own Cloudflare Tunnel](Remote-access-Cloudflare-Tunnel) is protected with Cloudflare Access, Cloudflare lets in only your paired phones. They carry the service token, and AI assistants that connect from their own cloud never do. That means Claude, ChatGPT, Grok and Grok Bot. **Let assistants in** gives them their own way in, without opening a gap in Access:

- They get a second address on the same tunnel, such as `https://mcp.example.com`.
- That address has its own Cloudflare Access application with **Managed OAuth** turned on. Cloudflare signs the assistant in with your own Cloudflare login, such as your email and a one-time code.
- FamilyFi checks Cloudflare's signature on every request and runs it as an agent you connected with **Rules only** or **Read only**.

Your phones, their address and their service token don't change.

This needs FamilyFi 2.2 or later.

**Pick this if** you protect your Advanced Cloudflare address with Cloudflare Access, and want Claude, ChatGPT, Grok or Grok Bot to see the household or block and unblock from anywhere.

**Not for you if** your address isn't protected with Cloudflare Access. Then these assistants reach FamilyFi without any of this: open **Connect an agent** on **Pair Device** and follow what it says. If you only use an assistant on a computer at home, Claude Desktop with the FamilyFi extension needs none of this either.

## What you need

- [Your own Cloudflare Tunnel](Remote-access-Cloudflare-Tunnel), published on **Pair Device**, with [Cloudflare Access](Remote-access-Cloudflare-Tunnel#optional-add-cloudflare-access) already on and your phones working.
- A second spare name on the same domain, such as `mcp.example.com`. It must not already have a DNS record.
- An assistant that lets you add a custom remote MCP server, also called a custom connector: Claude, ChatGPT, Grok (grok.com) or Grok Bot. Each one's plan decides whether you can.
- About 15 minutes.

## How it works

```
Your assistant ────► mcp.example.com ──► Cloudflare Access (Managed OAuth: you sign in) ──┐
                                                                                         ├─► cloudflared ──► FamilyFi remote access port (7002)
Your phones ───────► familyfi.example.com ─► Cloudflare Access (service token) ──────────┘
```

Both names go through the same tunnel to the same FamilyFi port. Each one has its own Access application, so the phones' rules and the assistants' rules never mix.

- At `mcp.example.com`, FamilyFi answers only its MCP address, `/api/v1/mcp`. Everything else there is "not found", including the phone app's API.
- Every request must carry the token Cloudflare adds after you sign in (`Cf-Access-Jwt-Assertion`). FamilyFi checks four things: it's signed with your team's keys, it was issued by your team, it's for this Access application (the **AUD tag**), and it hasn't expired. Anything else is refused.

## Set it up

### 1. Add the assistant address to your tunnel

1. In the [Cloudflare dashboard](https://dash.cloudflare.com/?to=/:account/tunnels), go to **Networking → Tunnels** and select the tunnel FamilyFi already uses.
2. On the **Routes** tab, select **Add route**, then **Published application**.
3. Enter a new subdomain, such as `mcp`, and pick the same **Domain** as your phones' address.
4. In **Service URL**, enter the same address as your phones' route:

   ```
   http://app:7002
   ```

5. Select **Add route**.

Don't open the new address in a browser yet. Until the next step it isn't protected by Access, and FamilyFi answers it with "not found" until step 4.

### 2. Create its Access application with Managed OAuth

1. Go to **Zero Trust → Access controls → Applications** and select **Create new application**.
2. Select **Self-hosted and private**, then **Add public hostname**, and choose the assistant name (`mcp`) and **Domain**.
3. Under **Access policies**, create a new policy:
   - **Action**: **Allow**
   - **Include**: **Emails**, and enter the email of each adult who will connect an assistant.

   Don't add the phones' service token here, and don't use a **Service Auth** policy. This application is for people signing in, not for phones.
4. Leave **Identity providers** as they are. Cloudflare's **One-time PIN** (a code sent to your email) works with no setup.
5. Select **Create**.
6. Find the new application in the list, select the three dots next to it, then **Edit**.
7. On the **Advanced settings** tab, turn on **Managed OAuth**, then select **Save**.
   - Leave **Allow localhost clients** and **Allow loopback clients** off. These assistants sign in from their own websites, not from your computer.
   - If you fill in **Allowed redirect URIs**, add the sign-in return address of each assistant you use. If an assistant's sign-in later stops on a Cloudflare error about its redirect address, add the address that error shows. At the time of writing they are:
     - Claude: `https://claude.ai/api/mcp/auth_callback`
     - ChatGPT: `https://chatgpt.com/connector_platform_oauth_redirect`
     - Grok and Grok Bot: xAI doesn't publish theirs. Leave **Allowed redirect URIs** empty, or add the address Cloudflare's error names the first time you connect.
   - **Grant session duration** is how long the assistant stays signed in to Cloudflare before you sign in again. Cloudflare suggests a week or two for agents.

> Use a separate application for the assistant name. Don't add `mcp.example.com` to your phones' Access application, and don't turn on Managed OAuth there. Phones would then be asked to sign in, which they can't do.

### 3. Copy two values from Cloudflare

- **AUD tag**: on the application's **Edit** page, under **Additional settings** (or **Basic information**), copy the **Application Audience (AUD) Tag**. It's 64 letters and digits, and stays the same unless you delete and recreate the application.
- **Team domain**: your Cloudflare Access team's address, `<your-team-name>.cloudflareaccess.com`. You'll find the team name in **Zero Trust → Settings**. It's also the address you see when Cloudflare asks you to sign in. FamilyFi also accepts the bare team name or its `https://` address.

Neither value is a secret.

### 4. Turn it on in FamilyFi

1. Open FamilyFi in a browser at home and go to **System → Pair Device**.
2. Under **Remote access**, on your Advanced Cloudflare address, select **Edit**.
3. Make sure **Protect with Cloudflare Access** is ticked. You don't need to paste the Client ID or Client Secret again; left blank, both keep the current token.
4. Tick **Let assistants in** and fill in:
   - **Assistant address**: `https://mcp.example.com`. That's `https://` and the name, with nothing after it, and it must be a different name from the phones' address.
   - **Team domain**: for example `example.cloudflareaccess.com`.
   - **AUD tag**: the 64-character tag from step 3.
5. Select **Use this address**.

The card's Cloudflare Access line now also shows **Assistants: mcp.example.com**.

### 5. Connect your assistant

Each adult does this once for each assistant.

1. On **Pair Device**, select **Connect an agent**.
2. Choose **Rules only** or **Read only**, then continue. **Full access** works on your home network only, so it can't be used here.
3. The sheet shows a **Prompt** and an **MCP address**, such as `https://mcp.example.com/api/v1/mcp`. Copy the **MCP address**.
4. Add it to your assistant as a custom connector:
   - **Claude**: **Settings → Connectors → Add custom connector**. Name it `FamilyFi` and paste the MCP address.
   - **ChatGPT**: **Settings → Apps & Connectors**. Turn on developer mode under **Advanced settings** if your plan needs it, then **Create**. Name it `FamilyFi`, paste the MCP address, and choose **OAuth** for authentication.
   - **Grok** (grok.com and the Grok apps): go to [grok.com/connectors](https://grok.com/connectors), select **New Connector**, then **Custom**, and paste the MCP address. On Grok Business or Enterprise, a team admin first adds it in the xAI console: **Grok Business → Connectors → Add Connector → Other**.
   - **Grok Bot**: in the Grok Bot desktop app, select **Connect apps**, then **Add a custom connector** at the bottom. Name it `FamilyFi`, choose **Remote HTTPS** as the type, and paste the MCP address into **Server URL**. Leave **HTTP headers** and the OAuth **Client ID** empty, since Cloudflare registers Grok Bot itself. Then select **Add plugin**. If your team admin's MCP policy blocks the address, Grok Bot can't save it; ask them to allow it.

   Grok and Grok Bot are separate: a connector added on grok.com doesn't appear in Grok Bot, or the other way round. Add FamilyFi to each one you use.
5. Select **Connect** (in Grok Bot, **Authorize** when it asks). A Cloudflare sign-in page opens in your browser. Sign in as one of the emails in your policy, for example with the one-time code Cloudflare emails you.
6. Start a new chat with the FamilyFi connector turned on, copy the **Prompt** from FamilyFi, and paste it in. The assistant connects with the code in it, and FamilyFi's sheet changes to **Agent connected**.

The code works once and expires after 15 minutes. If it expires, close the sheet and select **Connect an agent** again. Once connected, the assistant stays connected, even after Cloudflare asks you to sign in again. It ends when you revoke it or ask it to disconnect.

## Check it works

1. In a chat, ask the assistant "Who's in my FamilyFi household?". It should list your family groups.
2. On **Pair Device**, **Paired devices** lists the assistant as an agent, with when it was last seen.
3. Open `https://mcp.example.com` in a private browser window. Cloudflare should ask you to sign in before anything else. If you see anything from FamilyFi without signing in, the Access application isn't covering the name. Check step 2.
4. Your phones should keep working exactly as before.

## What the assistant can do

It acts as the adult who connected it, within the scope you chose:

- **Rules only**: read the household, block and unblock, pause, and allow or switch rules. It can't add, edit or delete groups or rules, or move devices.
- **Read only**: read groups, rules, devices and sync status. It can't change anything.

It never sees your password or the phones' service token, and it can never change accounts, gateway settings, remote access or paired devices. Before it connects, it can see FamilyFi's list of tools, but every one of them answers "not connected" until it connects with your code.

**One sign-in, one agent.** FamilyFi links each Cloudflare sign-in (each email) to one agent. If the same person adds FamilyFi to more than one assistant, say Claude and Grok, they all use the agent that connected first. Its name, scope and **Revoke** cover both. To give the second assistant its own agent, sign in to it as a different email allowed by your policy.

## Disconnect or revoke

- **Ask the assistant to disconnect from FamilyFi.** It revokes its own agent, and FamilyFi forgets the link.
- **Revoke** the agent on **Pair Device → Paired devices**. The next request from the assistant finds no link, and it asks for a new code.

Either way, to connect again, start from step 5 with a new code.

Removing the connector in your assistant stops the assistant from calling FamilyFi, but the agent stays on **Paired devices** until you revoke it.

## Turn it off

1. On **Pair Device**, select **Edit** on your address, untick **Let assistants in**, and select **Use this address**. FamilyFi stops answering the assistant address at once.
2. Revoke the assistants' agents on **Paired devices**.
3. In Cloudflare, delete the assistant's Access application and its tunnel route.

**Turn off Access** turns off **Let assistants in** too, because assistants can only come in beside Access. The confirmation reminds you to remove both Access applications in Cloudflare.

## Troubleshooting

**Connect an agent says "Claude, ChatGPT, Grok and Grok Bot can't get through Cloudflare Access".** **Let assistants in** isn't set on the published address. Follow step 4.

**Let assistants in isn't shown.** It appears only on an Advanced Cloudflare address with **Protect with Cloudflare Access** ticked.

**Use this address is greyed out.** With **Let assistants in** ticked, all three fields are needed.

**"Only a Cloudflare Tunnel you run can let assistants in through Cloudflare Access."** The address is a Cloudflare (Automatic), Tailscale, Quick tunnel or My domain route. Only **Cloudflare → Advanced** can have its own Access applications.

**"The assistant address must be an https address with no path" or "…a different hostname from the route's own".** Enter `https://` and the assistant name only, such as `https://mcp.example.com`, and not the phones' address.

**The AUD tag is refused.** Copy the **Application Audience (AUD) Tag** again, from the assistant's application, not the phones'. It's exactly 64 characters, letters a–f and digits.

**Adding the connector fails, or no Cloudflare sign-in opens.** Check that **Managed OAuth** is on for the assistant's application, and that you saved it. Without Managed OAuth, Cloudflare shows the assistant a login web page it can't use.

**Grok Bot's sign-in page closed, or it says to reconnect.** Grok Bot gives you about 10 minutes to finish signing in. In **Connect apps**, select **Reconnect** on FamilyFi and sign in again.

**Cloudflare's sign-in says you don't have access.** The email you signed in with isn't in the application's **Allow** policy. Add it in Cloudflare.

**Cloudflare shows an error about the redirect address.** Add the address it names to **Allowed redirect URIs** (step 2), or leave that list empty.

**The assistant says FamilyFi refused it with "cloudflare_access_invalid" (403).** Cloudflare let the request through, but FamilyFi couldn't check it. The message says why:
- *"…for another Cloudflare Access application"*: the **AUD tag** in FamilyFi is from a different application, often the phones'. Copy the assistant application's tag.
- *"…from another team"* or *"could not read the team's keys"*: the **Team domain** is wrong. It must be `<your-team-name>.cloudflareaccess.com`, and FamilyFi must be able to reach it over the internet.
- *"No Cloudflare Access token came with this request"*: the assistant name isn't covered by an Access application. Check step 2 right away.
- *"…names nobody who signed in"*: the request used a service token instead of a person's sign-in. Remove any **Service Auth** policy from the assistant's application.

**Cloudflare shows "Bad gateway" (502), or FamilyFi answers "not found" for the MCP address.** The assistant's tunnel route doesn't point at `http://app:7002`, or the **Assistant address** in FamilyFi isn't exactly the name you added. Check both.

**"That code is not for an agent" or "A code with Full access works on the home network only".** Use a code from **Connect an agent** with **Rules only** or **Read only**, not a phone's pairing code.

**"That pairing code was used, cancelled or has expired".** Close the sheet and select **Connect an agent** again for a new code.

**"Already connected".** This Cloudflare sign-in already has an agent. Use it as it is, or ask the assistant to disconnect first and then connect with the new code.

**The assistant was working and now asks for a code again.** Its agent was revoked, or wasn't used for 90 days, or **Let assistants in** was cleared. Connect again from step 5.

**You changed `FAMILYFI_ENCRYPTION_KEY`.** FamilyFi can no longer read what keeps each assistant connected. Revoke those agents and connect them again.

## How it's protected

- No public way past Access is opened. The assistant's address has its own Access application, and Cloudflare signs every visitor in before anything reaches your home.
- FamilyFi doesn't take Cloudflare's word for it alone. It checks the signature, team, application and expiry of every request with your team's published keys, and it ignores any other kind of sign-in at that address.
- At the assistant address, FamilyFi answers only the MCP address. The FamilyFi website, its sign-in page and the phones' API aren't reachable there.
- Assistants can't use **Full access**. They never see your password or the phones' service token. What keeps them connected is stored encrypted with your `FAMILYFI_ENCRYPTION_KEY`.
- Revoking the agent cuts the assistant off on its next request.
- Remote access settings are locked in the public demo.

---

**See also:** [Cloudflare Tunnel you run (Advanced)](Remote-access-Cloudflare-Tunnel) · [Phone and Watch app: AI agents](Phone-and-Watch-app#ai-agents) · [Troubleshooting and FAQ](Troubleshooting-and-FAQ)
