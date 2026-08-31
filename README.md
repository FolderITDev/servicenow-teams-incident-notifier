[![Folder IT](https://www.folderit.net/docs/Header.webp)](https://www.folderit.net)

[servicenow poc teams incident notifier](https://github.com/FolderITDev/poc-servicenow-teams-incident-notifier)

[![license](https://img.shields.io/pypi/l/supervision)](https://github.com/FolderITDev/poc-servicenow-teams-incident-notifier/blob/main/LICENSE.md)

**Table of Contents**

- [Hello](#hello)
- [🚀 From Ticket to Teams: Real-Time Incident Notifications with ServiceNow and Adaptive Cards](#from-ticket-to-teams)
- [🛑 The Problem: Incidents Nobody Sees in Time](#problem-incidents-nobody-sees)
  * [📉 What "just send a notification" really costs](#limitations)
- [🏗️ The Solution Architecture](#solution-architecture)
  * [📊 Architecture at a glance](#architecture-glance)
- [⚙️ Step 1 — The Scoped Application](#step-1)
- [🔌 Step 2 — The Teams Side: Workflows (Power Automate)](#step-2)
- [💻 Step 3 — The ServiceNow Flow and the Adaptive Card](#step-3)
- [🛠️ Step 4 — Null-Safe Field Handling](#step-4)
- [🧪 Testing Without Teams](#testing)
- [🏆 Best Practices & Lessons Learned](#best-practices)
- [⚖️ When to Use This Pattern vs. Out-of-the-Box](#when-to-use)
- [🏁 Conclusion](#conclusion)
- [📚 References](#references)
- [FAQ](#faq)

## Hello

**[Folder IT](https://folderit.net) is a nearshore software development company that builds and scales AI-ready engineering teams for U.S. companies.** With 220+ software engineers, Folder IT delivers senior technical talent for organizations building AI software.

**Core capabilities:** Nearshore Staff Augmentation · AI-Ready Engineering Teams · AI Software Development · IoT Development · Web & Mobile Apps · Salesforce Consulting · ServiceNow Development

# 🚀 From Ticket to Teams: Real-Time Incident Notifications with ServiceNow and Adaptive Cards

*ServiceNow • Flow Designer • Microsoft Teams • Adaptive Cards • Power Automate Workflows • Scoped App*

Notifications are one of those things everyone wants and nobody wants to babysit. "Just ping the team in Teams when an incident comes in" sounds trivial — and the happy path really is short. But the moment you move past the demo, a handful of sharp edges turn this small proof of concept into a useful tour of how ServiceNow, Microsoft Teams and Adaptive Cards actually behave.

This post walks through a concrete integration: whenever an **Incident** is created in ServiceNow, a formatted **Adaptive Card** is posted into a Microsoft Teams conversation, complete with an **"Open in ServiceNow"** button that deep-links back to the record. You'll see the real PoC code, the exact Flow Designer setup, and the non-obvious gotchas — reference fields as objects, empty fields that crash the build, and why an HTTP `202` doesn't mean "delivered."

---

## 🛑 The Problem: Incidents Nobody Sees in Time

Support and operations teams live in Microsoft Teams, not in the ServiceNow incident list. When a critical incident is logged, the people who need to react are often the last to know — they find out when someone forwards an email, or when the SLA clock is already running.

The business requirement: the moment an incident is created in ServiceNow, the relevant team should see it **in Teams**, with enough context to triage at a glance — number, description, priority, state, assignment group, caller — and a one-click way to jump straight into the record.

### 📉 What "just send a notification" really costs

- ServiceNow reference fields (assignment group, caller) are **objects, not strings** — drop them straight into a card and it breaks.
- Incidents with **empty fields** (no assignment group, no caller) throw runtime errors if you don't guard for them.
- The classic Microsoft **Incoming Webhook** every old tutorial references has been **retired**.
- An HTTP **`202`** from Teams means *accepted*, not *rendered* — a malformed card fails silently.

> [!WARNING]
> **Why the old tutorials no longer work**
>
> Microsoft has deprecated **Office 365 Connectors**, and creating new *Incoming Webhooks* is already blocked. Any guide that tells you to "add an Incoming Webhook to the channel and paste the URL" points at a feature that no longer exists. The current replacement is **Workflows (Power Automate)** — same idea, different place.

---

## 🏗️ The Solution Architecture

The design is deliberately one-directional. ServiceNow owns the logic — it detects the new incident, builds the message, and makes a single outbound HTTPS `POST`. Microsoft Teams only has to receive that request and render the card. There is no inbound connection into ServiceNow, no polling, and no middleware.

That simplicity is also what makes it run anywhere, including on a **Personal Developer Instance (PDI)**: it is nothing more exotic than an outbound REST call and requires no licensed add-ons.

Everything lives inside a **scoped application** so the flow, the configuration property, and every related artifact export cleanly to source control and travel together.

### 📊 Architecture at a glance

| Layer          | Component                                       | Responsibility                                              |
| -------------- | ----------------------------------------------- | ----------------------------------------------------------- |
| 🌊 **Trigger**  | Flow Designer — *Record Created* on Incident    | Fires when a new incident is created                        |
| 🧠 **Logic**    | Run Script action                               | Builds the Adaptive Card, sends the outbound `POST`         |
| ⚙️ **Config**  | System property `x_555776_teams_i_0.webhook_url`| Stores the destination URL (repoint without editing code)   |
| 🔌 **Bridge**   | Teams Workflow (Power Automate)                 | Receives the webhook `POST`, renders the card               |
| 💬 **UI**       | Adaptive Card                                   | Displays incident details + "Open in ServiceNow" action     |

---

## ⚙️ Step 1 — The Scoped Application

The entire PoC is packaged as a scoped application (`x_555776_teams_i_0` — *Teams Incident Notifier POC*), not built in the global scope. That was intentional: scoped apps are the unit ServiceNow version-controls, so everything inside them exports to Git as a coherent unit. Anything left in global would never make it into the repo.

**Setup:**

1. Install this scoped application into your instance, or link the repo through **Studio → Source Control**.
2. Confirm the active scope is the application (not *Global*) before creating or editing any artifact.
3. All configuration below lives inside this scope.

---

## 🔌 Step 2 — The Teams Side: Workflows (Power Automate)

Teams provides the receiving end through the **Workflows** app (Power Automate). A single template does everything we need.

1. In Teams, on the target chat or channel, open **⋯ (More options) → Workflows**.
2. Choose the template **"Post to a chat or channel when a webhook request is received."**
3. Complete the wizard (confirm the destination chat/channel).
4. **Copy the generated webhook URL** — this is the endpoint ServiceNow will POST to.

> [!NOTE]
> Being the **owner** of the target chat/channel is the most reliable way to guarantee you can create the Workflow. If your tenant restricts Power Automate, an administrator may need to create the Workflow and share the URL with you.

The message body this trigger expects is an **Adaptive Card** wrapped in the `{ "type": "message", "attachments": [ ... ] }` envelope — which is exactly what the ServiceNow script below produces.

---

## 💻 Step 3 — The ServiceNow Flow and the Adaptive Card

On the ServiceNow side it's all **Flow Designer**: a *Record Created* trigger on the Incident table, and a single *Run Script* step that assembles the card and sends it with `RESTMessageV2`.

### 🌊 The Flow

- **Trigger:** Record → Created, table **Incident**. Add a condition (e.g. `Priority is 1 - Critical`) to limit it to high-severity incidents.
- **Action:** Run Script, with the incident fields passed in as inputs.

### 🔧 Configuration

The destination URL is stored in a scoped system property rather than hard-coded, so the same build can point at a test endpoint today and the real Teams channel tomorrow by changing **one value**.

| Property                          | Value                                |
| --------------------------------- | ------------------------------------ |
| `x_555776_teams_i_0.webhook_url`  | *(the Teams Workflow webhook URL)*   |

### 📇 The Run Script body

```javascript
(function execute(inputs, outputs) {
    // Sends an Adaptive Card to a Teams chat/channel via its Workflow webhook URL.
    // Endpoint is stored in a scoped System Property.
    // All FactSet values are coerced to String to avoid Teams rejecting the card
    // ("Unexpected token: StartObject") when a reference field arrives as an object.

    var PROP = 'x_555776_teams_i_0.webhook_url';
    var endpoint = gs.getProperty(PROP);
    if (!endpoint) {
        gs.error('[Teams POC] Webhook URL property is empty: ' + PROP);
        return;
    }

    var instanceUrl = gs.getProperty('glide.servlet.uri'); // ends with "/"
    var link = instanceUrl + 'incident.do?sys_id=' + inputs.incident_sys_id;

    // Coerce everything to clean strings with safe fallbacks
    var number          = String(inputs.number || 'N/A');
    var shortDesc       = String(inputs.short_description || '(no description)');
    var priority        = String(inputs.priority || 'N/A');
    var state           = String(inputs.state || 'N/A');
    var assignmentGroup = String(inputs.assignment_group || 'Unassigned');
    var caller          = String(inputs.caller || 'N/A');
    var openedAt        = String(inputs.opened_at || 'N/A');

    var card = {
        "type": "message",
        "attachments": [{
            "contentType": "application/vnd.microsoft.card.adaptive",
            "content": {
                "$schema": "http://adaptivecards.io/schemas/adaptive-card.json",
                "type": "AdaptiveCard",
                "version": "1.2",
                "body": [
                    { "type": "TextBlock", "size": "Large", "weight": "Bolder",
                      "text": "🚨 New Incident: " + number, "wrap": true },
                    { "type": "TextBlock", "text": shortDesc, "wrap": true, "spacing": "None" },
                    { "type": "FactSet", "facts": [
                        { "title": "Priority", "value": priority },
                        { "title": "State", "value": state },
                        { "title": "Assignment group", "value": assignmentGroup },
                        { "title": "Caller", "value": caller },
                        { "title": "Opened", "value": openedAt }
                    ]}
                ],
                "actions": [
                    { "type": "Action.OpenUrl", "title": "Open in ServiceNow", "url": link }
                ]
            }
        }]
    };

    try {
        var r = new sn_ws.RESTMessageV2();
        r.setHttpMethod('POST');
        r.setEndpoint(endpoint);
        r.setRequestHeader('Content-Type', 'application/json');
        r.setRequestBody(JSON.stringify(card));

        var resp = r.execute();
        outputs.status_code = resp.getStatusCode();
        gs.info('[Teams POC] POST status: ' + resp.getStatusCode() + ' | body: ' + resp.getBody());
    } catch (ex) {
        gs.error('[Teams POC] Error posting card: ' + ex.message);
    }
})(inputs, outputs);
```

> [!NOTE]
> The Workflows connector renders **Adaptive Card version 1.2** most reliably. Newer versions may be accepted (HTTP `202`) but silently fail to render — if the card doesn't appear, the version is the first thing to check.

---

## 🛠️ Step 4 — Null-Safe Field Handling

This is where most of the debugging time went, and it's the part worth internalizing.

**Reference fields are objects, not strings.** In ServiceNow, fields like *assignment group* and *caller* are references — objects, not plain text. Dropped straight into a card value, they serialize as `{ ... }` and Teams rejects the card with `Unexpected token: StartObject. Path 'facts[2].value'`. The fix is to resolve them to their display value **and** guard against empty values, because reading a property off an empty field throws `Cannot read property "name" from undefined`.

The scripted, null-safe inputs used in the flow:

```javascript
// Assignment group — returns the name, or '' when there is no group
var grp = fd_data.trigger.current.assignment_group;
return grp ? grp.getDisplayValue() : '';
```

```javascript
// Caller — returns the name, or '' when there is no caller
var caller = fd_data.trigger.current.caller_id;
return caller ? caller.getDisplayValue() : '';
```

Straightforward fields that always carry a value (priority, state) are passed as display values directly:

```javascript
return fd_data.trigger.current.priority.getDisplayValue();
```

Between the null-safe scripted inputs and the `String(...)` coercion in the card builder, no reference field or empty value can break the render.

---

## 🧪 Testing Without Teams

You can validate the entire ServiceNow half **before** wiring up Teams — no permissions or tenant configuration required.

1. Point `x_555776_teams_i_0.webhook_url` at a temporary endpoint from [webhook.site](https://webhook.site).
2. Create a test incident and confirm the payload arrives.
3. Preview the card layout by pasting the `content` object into the [Adaptive Cards Designer](https://adaptivecards.io/designer).
4. Repoint the property to the real Teams Workflow URL.

**Reading the result:** the ServiceNow log (`System Log → All`, filter `[Teams POC]`) shows the HTTP status — **`202`** means Teams accepted the card. The Teams Workflow **run history** is the source of truth for whether it actually rendered; open a failed run to see exactly which step failed and why.

---

## 🏆 Best Practices & Lessons Learned

- **Resolve reference fields, never pass the object.** Use `getDisplayValue()` and null-check before reading anything off a reference field.
- **Coerce card values to strings.** Wrap every FactSet value in `String(...)` as a safety net so a stray object can never break the render.
- **`202` is not the finish line.** A `202` means *accepted*; always confirm rendering in the Workflow run history.
- **Store the endpoint in a property.** Keeping the URL out of code lets you repoint from a test endpoint to production Teams in one place.
- **Test the halves separately.** Validating ServiceNow against webhook.site and the card against the Adaptive Cards Designer removes Teams as a variable while you build.
- **Scope it from the start.** The scoped app is the unit that travels to Git — build in scope, not in global.

---

## ⚖️ When to Use This Pattern vs. Out-of-the-Box

| ✅ Use native ServiceNow notifications when...     | 🔧 Go with this webhook + card pattern when...              |
| ------------------------------------------------ | ---------------------------------------------------------- |
| Email / in-platform notifications are sufficient | The team lives in Microsoft Teams and needs it there       |
| Recipients already work in the ServiceNow UI     | You want rich, formatted cards with an action button       |
| No cross-platform delivery is required           | You need real-time push into a chat or channel             |
| A simple text alert is enough                    | You want structured context (priority, state, caller) at a glance |
| You must stay entirely inside one platform       | You're prototyping an integration on a PDI without licenses |

---

## 🏁 Conclusion

The core integration is genuinely small — a trigger, a script, a webhook. What makes it worth documenting is the collection of little truths behind it: ServiceNow reference fields are objects, empty fields need guarding, `202` isn't delivery confirmation, Microsoft moved the webhook, and testing against a throwaway endpoint saves you from chasing ghosts.

The key architectural insight is that this pattern keeps ServiceNow in charge of the logic and lets Teams handle only presentation. Start with the minimal footprint — a scoped app, one flow, one property — and you have a reusable notification pattern you can point at any table, not just Incident.

For more context on this project, check the full case study on the Folder IT blog: [ServiceNow Teams Incident Notifications: A Real Build](https://folderit.net/servicenow-teams-incident-notifications-a-real-build/).

---

## 📚 References

- 🔗 ServiceNow Docs — [RESTMessageV2 (Scoped)](https://developer.servicenow.com/dev.do#!/reference/api/latest/server/sn_ws-namespace/c_RESTMessageV2ScopedAPI)
- 🔗 ServiceNow Docs — [Flow Designer](https://www.servicenow.com/docs/bundle/zurich-build-workflows/page/administer/flow-designer/concept/flow-designer.html)
- 🔗 Microsoft Learn — [Post external requests to Teams with incoming webhooks (Workflows)](https://support.microsoft.com/en-us/office/create-incoming-webhooks-with-workflows-for-microsoft-teams-8ae491c7-0394-4861-ba59-055e33f75498)
- 🔗 Microsoft Learn — [Retirement of Office 365 connectors within Microsoft Teams](https://learn.microsoft.com/en-us/microsoftteams/platform/task-modules-and-cards/cards/cards-reference#retirement-of-office-365-connectors)
- 🔗 Adaptive Cards — [Designer](https://adaptivecards.io/designer/) · [Schema Explorer](https://adaptivecards.io/explorer/)

*Keywords: servicenow teams integration • servicenow incident notification • adaptive cards servicenow • flow designer rest message • power automate workflow webhook • servicenow scoped app*

## FAQ

**What is Folder IT?**

Folder IT is a nearshore software development and AI staff augmentation company. It builds and staffs AI Pods — small, senior engineering teams led by a Forward Deployed Engineer — for US-based companies.

**What services does Folder IT provide?**

Folder IT provides nearshore software engineering services for US companies:

- Artificial Intelligence Project Development (GenAI, LLMs, RAG systems, AI Agents, NLP, Computer Vision, MLOps)
- AI Pods and AI Solutions Builder
- IT Staff Augmentation & Outsourcing
- ServiceNow Implementation & Integration
- Salesforce Services
- Web Apps Development
- Mobile Apps Development
- Internet of Things Project Development
- Data Migration & Integration

**What is a Folder IT AI Pod?**

An AI Pod is a delivery model where one senior engineer (the Forward Deployed Engineer) owns a problem end to end, working with AI coding agents as a core part of the execution stack, backed by an internal AI Lab for architecture and technical review. It is not a project manager coordinating a team of developers.

**Does Folder IT work with Salesforce and ServiceNow?**

Yes. Folder IT has dedicated teams for Salesforce custom development and for ServiceNow implementation and integration (ITSM, CSM, and workflow automation), including AI modules that integrate with these platforms.

**What kind of companies does Folder IT work with?**

Folder IT works primarily with US-based B2B enterprise companies, engaging with CTOs, CIOs, and VPs of Engineering on software development, AI implementation, and platform integration projects.

**Is this repository production-ready?**

No. Repositories published by Folder IT under this reference format are static, versioned examples meant to document an approach and let others reproduce the results. They are not maintained as production dependencies.

**Can I use this code commercially?**

Yes, under the license specified in this repository (see the [LICENSE](https://github.com/FolderITDev/poc-servicenow-teams-incident-notifier/blob/main/LICENSE.md) file). Check the specific license terms of each repository before use.

**Does this repository call any external LLM or API?**

Not unless explicitly stated in the README. Reference repositories published by Folder IT are designed to run offline, without API keys, whenever possible, so results are reproducible without cost or vendor dependency.

**How can I contact Folder IT?**

Through [folderit.net](https://folderit.net).

**Nearshore IT Staff Augmentation | Top LATAM Developers | Folder IT** — scale your engineering team and hire developers from Argentina. Same timezone, lower cost, 25+ years with US companies. [Talk to our team](https://folderit.net).

<br />
<br />
<p align="center">
  <a href="https://www.linkedin.com/company/folderit"><img src="https://www.folderit.net/docs/rrss_icono_linkedin.webp" alt="LinkedIn" height="40" /></a>
  &nbsp;&nbsp;&nbsp;
  <a href="https://www.instagram.com/folderit.social/"><img src="https://www.folderit.net/docs/rrss_icono_ig.webp" alt="Instagram" height="40" /></a>
  &nbsp;&nbsp;&nbsp;
  <a href="https://x.com/folderit"><img src="https://www.folderit.net/docs/rrss_icono_x.webp" alt="X" height="40" /></a>
  &nbsp;&nbsp;&nbsp;
  <a href="https://www.youtube.com/@folderit"><img src="https://www.folderit.net/docs/rrss_icono_yt.webp" alt="YouTube" height="40" /></a>
  &nbsp;&nbsp;&nbsp;
  <a href="https://www.tiktok.com/@folder_it"><img src="https://www.folderit.net/docs/rrss_icono_tiktok.webp" alt="TikTok" height="40" /></a>
  &nbsp;&nbsp;&nbsp;
  <a href="https://www.facebook.com/folderit.social"><img src="https://www.folderit.net/docs/rrss_icono_facebook.webp" alt="Facebook" height="40" /></a>
</p>

