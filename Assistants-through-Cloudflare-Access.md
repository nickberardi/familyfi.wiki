# AI assistants through Cloudflare Access

You can let an [AI assistant](AI-assistants), such as Claude or ChatGPT, reach FamilyFi through your own Cloudflare Tunnel, set up as in [Cloudflare (Advanced)](Remote-access-Cloudflare-Tunnel), at an address protected with Cloudflare Access.

With Access on, Cloudflare lets in only requests that carry your phones' service token. An assistant runs on its maker's servers and never has that token, so Cloudflare turns it away. **Cloudflare Access** under **Remote access for AI assistants** on **Pair Agent** gives assistants their own address, with its own Access application:

- The assistants' address is a second name on the same tunnel, such as `https://mcp.example.com`.
- Its Access application has **Managed OAuth** turned on, so Cloudflare asks you to sign in when you connect the assistant, for example with your email and a code Cloudflare sends you.
- FamilyFi checks Cloudflare's signature on every request, and runs it as an agent you connected with **Rules only** or **Read only**.

Your phones, their address and their service token stay as they are.

This needs FamilyFi 2.2 or later.

**Pick this if** you run your own Cloudflare Tunnel, usually with your phones' address protected by Cloudflare Access, and want an AI assistant to see the household or block and unblock from anywhere.

**Not for you if** your address isn't protected with Cloudflare Access. Assistants can then use your phones' address: choose **Same as devices** on **Pair Agent** and follow [AI assistants](AI-assistants). Claude Desktop with the FamilyFi extension, on a computer at home, doesn't need this page either.

## What you need

- Your own Cloudflare Tunnel, set up as in [Cloudflare (Advanced)](Remote-access-Cloudflare-Tunnel), pointed at FamilyFi's remote access port, `http://app:7002`. Your phones may use it with [Cloudflare Access](Remote-access-Cloudflare-Tunnel#optional-add-cloudflare-access) already on.
- A second spare name on the same domain, such as `mcp.example.com`. It must not already have a DNS record.
- An [AI assistant](AI-assistants) whose plan lets you add a custom connector (a remote MCP server).
- About 15 minutes.

## How it works

```mermaid
flowchart LR
    assistant(["Your AI assistant<br/>Claude, ChatGPT"])
    phones(["Your phones<br/>and Watches"])

    subgraph cloudflare ["Cloudflare"]
        direction TB
        assistantApp["<b>mcp.example.com</b><br/>Access application for assistants<br/>you sign in"]
        phonesApp["<b>familyfi.example.com</b><br/>Access application for phones<br/>service token"]
    end

    subgraph home ["Your home"]
        direction TB
        cloudflared["cloudflared<br/>your tunnel"]
        port["FamilyFi<br/>remote access port 7002"]
        mcp["MCP address only<br/>/api/v1/mcp"]
        api["The phone app's API<br/>/api/v1/…"]
    end

    assistant --> assistantApp --> cloudflared
    phones --> phonesApp --> cloudflared
    cloudflared --> port
    port -- "at mcp.example.com" --> mcp
    port -- "at familyfi.example.com" --> api

    classDef who fill:#eef4ff,stroke:#3b6fd8,color:#0b1b33
    classDef cf fill:#fff3e6,stroke:#f38020,color:#2b1a05
    classDef ff fill:#e6f6f3,stroke:#1f9d8a,color:#06251f
    class assistant,phones who
    class assistantApp,phonesApp cf
    class cloudflared,port,mcp,api ff
    style cloudflare fill:transparent,stroke:#f38020
    style home fill:transparent,stroke:#1f9d8a
```

Both names go through the same tunnel to the same FamilyFi port. Each has its own Access application, so the phones' policy and the assistants' policy stay apart.

- At `mcp.example.com`, FamilyFi answers only its MCP address, `/api/v1/mcp`. Everything else there, the phone app's API included, is "not found".
- Every request must carry the token Cloudflare adds once you have signed in (`Cf-Access-Jwt-Assertion`). FamilyFi refuses it unless it is signed with your team's keys, was issued by your team, is for this Access application (the **AUD tag**), and hasn't expired.

## Set it up

Keep everything you set up in [Cloudflare (Advanced)](Remote-access-Cloudflare-Tunnel): the tunnel, the `cloudflared` container, and the phones' route, service token and Access application. Don't create another tunnel or container, and don't change the phones' route or Access application. Assistants need two more things in Cloudflare, a second name and its own Access application, and three values in FamilyFi.

### 1. Add a second name to the same tunnel

Add one more route to the tunnel you already run, the way you added the phones' route in [Point your address at FamilyFi](Remote-access-Cloudflare-Tunnel#3-point-your-address-at-familyfi), but with a **new subdomain**, such as `mcp`. The **Service URL** is the same, `http://app:7002`.

FamilyFi tells phones and assistants apart by the name a request arrives at, so the assistants' name must be different from the phones'. FamilyFi refuses one that matches.

Don't open the new address in a browser yet. Access doesn't cover it until step 2, and FamilyFi answers it with "not found" until step 4.

### 2. Create its own Access application, with Managed OAuth

Create it the way you made the phones' one in [Create the Access application](Remote-access-Cloudflare-Tunnel#3-create-the-access-application), with these differences:

- Under **Add public hostname**, choose the assistant name (`mcp`), not the phones' one.
- The policy lets people in, not phones:
  - **Action**: **Allow**, not **Service Auth**
  - **Include**: **Emails**, and enter the email of each administrator who will connect an assistant.

  Don't add the phones' service token here, and don't add a **Service Auth** policy.
- Skip **401 Response for Service Auth policies**. It's only for the phones' application.
- Leave the sign-in methods as they are. New Zero Trust accounts sign people in with the **Cloudflare identity provider** by default. If yours has none, add **One-time PIN** (a code sent to your email) under **Zero Trust → Integrations → Identity providers**.

Then turn on Managed OAuth (marked Beta in Cloudflare's docs). Cloudflare offers it only once the application exists:

1. Find the new application under **Zero Trust → Access controls → Applications**, select the three dots next to it, then **Edit**.
2. On the **Advanced settings** tab, turn on **Managed OAuth**:
   - Leave **Allow localhost clients** and **Allow loopback clients** off. Assistants sign in from their own websites.
   - Under **Allowed redirect URIs**, add the sign-in return address of each assistant you use. Cloudflare lets an assistant register only if its return address is on this list, so an empty list turns every assistant away. Today they are:
     - Claude: `https://claude.ai/api/mcp/auth_callback` and `https://claude.com/api/mcp/auth_callback`. Add both: Claude says the first may change to the second.
     - ChatGPT: `https://chatgpt.com/connector_platform_oauth_redirect`
     - Others, including Grok and Grok Bot, may not publish theirs. Ask their maker for it, then add it here.
   - **Grant session duration** is how long the assistant stays signed in to Cloudflare before you sign in again. Cloudflare suggests one to two weeks for agents.
   - Leave **Access token lifetime** at Cloudflare's default (15 minutes). The assistant renews it on its own.
3. Select **Save**.

> Keep the assistants' name in its own application. Don't add `mcp.example.com` to the phones' Access application, and don't turn on Managed OAuth there: phones can't sign in, so Cloudflare would turn them away.

### 3. Copy two values from Cloudflare

- **AUD tag**: on the assistant application's **Edit** page, under **Additional settings**, copy the **Application Audience (AUD) Tag**. It's 64 letters and digits, and stays the same unless you delete and recreate the application.
- **Team domain**: your Cloudflare Access team's address, `<your-team-name>.cloudflareaccess.com`. You'll find the team name in **Zero Trust → Settings**. It's also the address you see when Cloudflare asks you to sign in. FamilyFi also accepts the bare team name or its `https://` address.

Neither value is secret.

### 4. Turn it on in FamilyFi

1. Open FamilyFi in a browser at home and go to **Pair Agent**.
2. Under **Remote access for AI assistants**, choose **Cloudflare Access**.
3. Fill in:
   - **Assistant address**: `https://mcp.example.com`. That's `https://` and the name, with nothing after it, and it must be a different name from the phones' address.
   - **Team domain**: for example `example.cloudflareaccess.com`.
   - **AUD tag**: the 64-character tag from step 3.
4. Select **Use this address**.

The card now shows the **MCP address**, `https://mcp.example.com/api/v1/mcp`, and **Not reached yet** until an assistant connects.

### 5. Connect your assistant

Each administrator does this once for each assistant.

1. On **Pair Agent**, select **Connect an agent**.
2. Choose **Rules only** or **Read only**, then continue. **Full access** works on your home network only, so it can't be used here.
3. The sheet shows a **Prompt** and an **MCP address**, such as `https://mcp.example.com/api/v1/mcp`. Copy the **MCP address**.
4. Add it to your assistant as a custom connector named `FamilyFi`. [AI assistants](AI-assistants) lists where each one keeps them, with step-by-step details. Leave any header or client ID fields empty.
5. Select **Connect** (or **Authorize**, depending on the assistant). A Cloudflare sign-in page opens in your browser. Sign in as one of the emails in your policy, for example with the code Cloudflare emails you.
6. Start a new chat with the FamilyFi connector turned on, copy the **Prompt** from FamilyFi, and paste it in. The assistant connects with the code in it, and FamilyFi's sheet changes to **Agent connected**.

The code works once and expires after 15 minutes. If it expires, close the sheet and select **Connect an agent** again. Once connected, the assistant stays connected, even after Cloudflare asks you to sign in again. It ends when you revoke it or ask it to disconnect.

## Check it works

1. In a chat, ask the assistant "Who's in my FamilyFi household?". It should list your family groups.
2. On **Pair Agent**, **Paired agents** lists the assistant, with when it was last seen, and **Remote access for AI assistants** shows when it last reached FamilyFi.
3. Open `https://mcp.example.com` in a private browser window. Cloudflare should ask you to sign in before anything else. If you see anything from FamilyFi without signing in, the Access application isn't covering the name. Check step 2.
4. Your phones should keep working exactly as before.

## What the assistant can do

It acts as the administrator who connected it, within the scope you chose:

- **Rules only**: read the household, block and unblock, pause, and allow or switch rules. It can't add, edit or delete groups or rules, or move devices.
- **Read only**: read groups, rules, devices and sync status. It can't change anything.

It never sees your password or the phones' service token, and it can't change accounts, gateway settings, remote access or paired devices. Before it connects with your code it can see FamilyFi's list of tools, and each one answers "not connected".

FamilyFi links each Cloudflare sign-in (each email) to one agent. If you add FamilyFi to two assistants and sign in to both with the same email, both use the agent that connected first, with its name and scope, and its **Revoke** cuts off both. To give the second assistant its own agent, sign in to it with another email your policy allows.

## Disconnect or revoke

- **Ask the assistant to disconnect from FamilyFi.** It revokes its own agent, and FamilyFi forgets the link.
- **Revoke** the agent on **Pair Agent → Paired agents**. The next request from the assistant finds no link, and it asks for a new code.

Either way, to connect again, start from step 5 with a new code.

Removing the connector in your assistant stops the assistant from calling FamilyFi, but the agent stays on **Paired agents** until you revoke it.

## Turn it off

1. On **Pair Agent**, under **Remote access for AI assistants**, choose **Off** or another choice, and select **Stop using Cloudflare Access** to confirm. FamilyFi stops answering the assistant address at once, and revokes the assistants' agents.
2. In Cloudflare, delete the assistant's Access application and its tunnel route.

Changing the **Team domain** also revokes the agents linked through the old one, so each assistant connects again with a new code. Turning off Access for your phones' address leaves the assistants' address as it is.

## Troubleshooting

**Cloudflare won't add the route, saying the name or its DNS record already exists.** You entered the phones' name. Their route is already done and stays as it is; enter a new name, such as `mcp`, for the assistants (step 1).

**Pair Agent says "AI assistants can't get through Cloudflare Access".** **Same as devices** is chosen and your phones' address is behind Cloudflare Access. Choose **Cloudflare Access** and follow step 4.

**Use this address is grayed out.** All three fields are needed.

**"The assistant address must be an https address with no path" or "…a hostname of its own, not one a Remote access route uses".** Enter `https://` and the assistant name only, such as `https://mcp.example.com`, and not the phones' address.

**The AUD tag is refused.** Copy the **Application Audience (AUD) Tag** again, from the assistant's application, not the phones'. It's exactly 64 characters, letters a–f and digits.

**Claude says it "couldn't register with FamilyFi's sign-in service".** Cloudflare turned away Claude's return address. Add both Claude addresses to **Allowed redirect URIs** (step 2), save, then remove the connector in Claude and add it again. Other assistants show a similar message for the same reason.

**Adding the connector fails, or no Cloudflare sign-in opens.** Check that **Managed OAuth** is on for the assistant's application, and that you saved it. Without Managed OAuth, Cloudflare shows the assistant a login web page it can't use.

**Grok Bot's sign-in page closed, or it says to reconnect.** Grok Bot gives you about 10 minutes to finish signing in. In **Connect apps**, select **Reconnect** on FamilyFi and sign in again.

**Cloudflare's sign-in says you don't have access.** The email you signed in with isn't in the application's **Allow** policy. Add it in Cloudflare.

**Cloudflare shows an error about the redirect address.** Add the address it names to **Allowed redirect URIs** (step 2).

**The assistant says FamilyFi refused it with "cloudflare_access_invalid" (403).** Cloudflare let the request through, but FamilyFi couldn't check it. The message says why:
- *"…for another Cloudflare Access application"*: the **AUD tag** in FamilyFi is from a different application, often the phones'. Copy the assistant application's tag.
- *"…from another team"* or *"could not read the team's keys"*: the **Team domain** is wrong. It must be `<your-team-name>.cloudflareaccess.com`, and FamilyFi must be able to reach it over the internet.
- *"No Cloudflare Access token came with this request"*: the assistant name isn't covered by an Access application. Check step 2 right away.
- *"…names nobody who signed in"*: the request used a service token instead of a person's sign-in. Remove any **Service Auth** policy from the assistant's application.

**Cloudflare shows "Bad gateway" (502), or FamilyFi answers "not found" for the MCP address.** The assistant's tunnel route doesn't point at `http://app:7002`, or the **Assistant address** in FamilyFi isn't exactly the name you added. Check both.

**"That code is not for an agent" or "A code with Full access works on the home network only".** Use a code from **Connect an agent** with **Rules only** or **Read only**, not a phone's pairing code.

**"That pairing code was used, cancelled or has expired".** Close the sheet and select **Connect an agent** again for a new code.

**"Already connected".** This Cloudflare sign-in already has an agent. Use it as it is, or ask the assistant to disconnect first and then connect with the new code.

**The assistant was working and now asks for a code again.** Its agent was revoked, or wasn't used for 90 days, or **Remote access for AI assistants** was moved off **Cloudflare Access**, or the **Team domain** changed. Connect again from step 5.

**You changed `FAMILYFI_ENCRYPTION_KEY`.** FamilyFi can no longer read what keeps each assistant connected. Revoke those agents and connect them again.

## How it's protected

- Access still covers everything. The assistants' address has its own Access application, and Cloudflare signs every visitor in before anything reaches your home.
- FamilyFi checks the signature, team, application and expiry of every request itself, with your team's published keys, and ignores any other kind of sign-in at that address.
- At the assistant address, FamilyFi answers only the MCP address. The FamilyFi website, its sign-in page and the phones' API aren't reachable there.
- Assistants can't use **Full access**. They never see your password or the phones' service token. What keeps them connected is stored encrypted with your `FAMILYFI_ENCRYPTION_KEY`.
- Revoking the agent cuts the assistant off on its next request.
- Remote access, for devices and for AI assistants, can't be changed on the [live demo](https://demo.getfamilyfi.com).

---

**See also:** [AI assistants](AI-assistants) · [Cloudflare (Advanced)](Remote-access-Cloudflare-Tunnel) · [Phone and Watch app: AI agents](Phone-and-Watch-app#ai-agents) · [Troubleshooting and FAQ](Troubleshooting-and-FAQ)
