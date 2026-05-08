# Amazon Connect — Komprehensibong Guide (Tagalog)

## Ano ang Amazon Connect?

**Amazon Connect** = cloud-based contact center ng AWS. Ito yung platform para sa mga customer service operations — voice calls, chat, email, SMS, at iba pang channels.

Hindi mo na kailangan ng physical na PBX o telephony hardware. Lahat nasa cloud, pay-per-use, at scalable.

---

## Bakit Amazon Connect?

| Traditional Contact Center | Amazon Connect |
|---------------------------|----------------|
| Malaking upfront cost (hardware, licenses) | Pay-per-minute/per-message lang |
| Months para mag-setup | Hours to days lang |
| Fixed capacity (kailangan mag-plan ahead) | Auto-scales based on demand |
| Mahirap mag-integrate | Native AWS integrations + APIs |
| Vendor lock-in | Open platform, customizable |

---

## Glossary — Mga Terminolohiya

| Term | Tagalog Explanation |
|------|-------------------|
| **IVR** (Interactive Voice Response) | Yung automated na boses na naririnig mo pag tumawag ka — "Press 1 for sales, Press 2 for support" |
| **DTMF** (Dual-Tone Multi-Frequency) | Yung tunog pag pinindot mo yung number sa phone — ito yung ginagamit ng IVR para malaman kung ano pinindot mo |
| **DID** (Direct Inward Dialing) | Yung actual na phone number na tinatawagan ng customer — pwedeng local, toll-free, o international |
| **Queue** | Pila ng mga tawag/chat na naghihintay ng available na agent |
| **Routing Profile** | Set of rules kung aling queues ang pwedeng i-handle ng isang agent at anong priority |
| **Contact Flow** | Yung "flowchart" ng customer journey — mula sa pagtawag hanggang sa matapos ang interaction |
| **ACW** (After Contact Work) | Yung time pagkatapos ng call para mag-notes, mag-disposition, mag-wrap up ang agent |
| **PIQ** (Position in Queue) | Pang-ilan ka sa pila — "You are caller number 3" |
| **EWT** (Estimated Wait Time) | Estimated na oras bago ka ma-connect sa agent — "Your estimated wait time is 2 minutes" |
| **CTR** (Contact Trace Record) | Record ng bawat interaction — sino tumawag, kailan, gaano katagal, ano nangyari |
| **CCP** (Contact Control Panel) | Yung interface ng agent para mag-answer, hold, transfer ng calls |
| **Whisper** | Message na naririnig lang ng agent bago ma-connect sa customer — "This call is from the Sales queue" |
| **Barge-in** | Supervisor pwedeng pumasok sa live call para makinig o makipag-usap |
| **CSAT** (Customer Satisfaction) | Survey score — "How satisfied are you? 1-5" |
| **SLA** (Service Level Agreement) | Target na percentage ng calls na nasasagot within X seconds |
| **AHT** (Average Handle Time) | Average na tagal ng isang interaction (talk time + hold time + ACW) |
| **ASA** (Average Speed of Answer) | Average na oras bago ma-answer ang call |
| **Callback** | Customer leaves their number, system calls them back pag may available na agent |
| **Transfer** | Pag-lipat ng call sa ibang agent, queue, o external number |
| **Hold** | Pag-pause ng conversation — customer nakarinig ng hold music |
| **Disposition** | Category/label na nilalagay ng agent pagkatapos ng call — "Resolved", "Follow-up needed", etc. |
| **Omnichannel** | Multiple channels (voice, chat, email, SMS) sa iisang platform |
| **Contact Lens** | AWS AI service na nag-a-analyze ng conversations — sentiment, categories, compliance |
| **Amazon Q in Connect** | AI assistant na tumutulong sa agents real-time — nag-su-suggest ng answers mula sa knowledge base |
| **Customer Profiles** | Unified view ng customer data — history, preferences, contact info |
| **Cases** | Ticket/issue tracking — para sa mga concerns na hindi na-resolve sa isang interaction |
| **Tasks** | To-do items para sa agents — follow-ups, callbacks, manual actions |
| **Outbound Campaigns** | Automated na pag-tawag/SMS/email sa list ng customers |
| **Evaluation Forms** | Scorecard para sa QA — supervisors nag-ra-rate ng agent performance |
| **Security Profile** | Set of permissions — ano ang pwede at hindi pwede gawin ng isang user |
| **Instance** | Yung Amazon Connect deployment mo — may sariling phone numbers, users, flows |

---

## Amazon Connect Features (2026 Latest)

### Core Features

| Feature | Ano ito | Benefit |
|---------|---------|---------|
| **Voice** | Inbound/outbound calls | Primary channel para sa customer service |
| **Chat** | Web chat, in-app messaging | Async communication, multiple concurrent chats |
| **Email** | Native email channel (2025+) | Agents handle email sa same workspace |
| **SMS** | Inbound/outbound text messages | Quick notifications, appointment reminders |
| **Video** | Video calling capability | Face-to-face support for complex issues |
| **Tasks** | Internal work items | Track follow-ups, assign work to agents |
| **Cases** | Issue/ticket management | End-to-end issue tracking across interactions |

### AI & ML Features

| Feature | Ano ito | Paano gamitin |
|---------|---------|---------------|
| **Contact Lens** | Real-time at post-call analytics — sentiment, categories, compliance | Auto-detect angry customers, flag compliance issues |
| **Amazon Q in Connect** | AI agent assist — real-time answers mula sa KB | Agent gets suggested responses during live call |
| **AI Agents (Nova Sonic)** | Fully automated voice AI — conversational IVR | Customer talks to AI, no human needed for simple queries |
| **Auto QA / Evaluations** | Automated scoring ng agent performance | 100% of calls evaluated (vs manual 2-5%) |
| **Generative AI Summaries** | Auto-generated call summaries | No more manual ACW notes — AI writes the summary |
| **AI-powered Forecasting** | Predict future call volumes | Better staffing decisions |
| **AI-powered Scheduling** | Optimal agent schedules | Right agents at the right time |
| **Customer Profiles AI** | AI-generated customer insights | Agents see predicted needs before answering |

### Workforce Management (WFM)

| Feature | Ano ito |
|---------|---------|
| **Forecasting** | Predict kung ilang calls/chats ang darating based on historical data |
| **Capacity Planning** | Ilang agents ang kailangan per shift |
| **Scheduling** | Auto-generate ng agent schedules based on forecast |
| **Schedule Adherence** | Track kung sumusunod ba ang agents sa schedule nila |
| **Intraday Management** | Real-time adjustments pag biglang dumami ang calls |

### Unlimited AI (Add-on)

Pag nag-enable ka ng **Amazon Connect Unlimited AI**, kasama na lahat ng AI features sa isang flat rate per agent:
- Contact Lens (real-time + post-call)
- Amazon Q in Connect (agent assist)
- Generative AI summaries
- Auto QA evaluations
- AI-powered forecasting & scheduling

---

## Standard Instance Configuration

### Naming Convention

| Resource | Pattern | Example |
|----------|---------|---------|
| Instance | `{client}-{env}` | `stb-prod`, `aamc-dev` |
| Queues | `{client}-{department}-{channel}` | `stb-sales-voice`, `stb-support-chat` |
| Contact Flows | `{client}-{type}-{purpose}` | `stb-inbound-main`, `stb-transfer-escalation` |
| Routing Profiles | `{client}-{role}` | `stb-agent-general`, `stb-supervisor` |
| Security Profiles | `{client}-{access-level}` | `stb-agent`, `stb-admin`, `stb-readonly` |
| Hours of Operation | `{client}-{schedule}` | `stb-business-hours`, `stb-24x7` |

### Security Profiles

| Profile | Permissions |
|---------|------------|
| **Admin** | Full access — manage users, flows, phone numbers, settings |
| **Supervisor** | View metrics, listen to recordings, evaluate agents, manage queues |
| **Agent** | Handle contacts, view own metrics, access CCP |
| **QA Analyst** | Listen to recordings, fill evaluation forms, view Contact Lens |
| **Read-Only** | View dashboards and reports only |

### Voice Configuration

| Setting | Standard Value | Purpose |
|---------|---------------|---------|
| Recording | Both IVR + Agent legs | Full conversation captured for QA |
| Contact Lens | Enabled | AI analytics on all calls |
| ACW Timeout | 60-120 seconds | Time for agent to wrap up |
| Hold Flow | Music + periodic message | "Your call is important to us" |
| Transfer Flow | Warm transfer default | Agent stays on line during transfer |
| Whisper Flow | Queue name announcement | Agent knows which queue the call came from |

### Custom Agent States

| State | Purpose |
|-------|---------|
| Available | Ready to receive contacts |
| Break | Short break (15 min) |
| Lunch | Meal break (30-60 min) |
| Training | In training session |
| Meeting | In team meeting |
| Back Office | Doing non-contact work |
| Coaching | Being coached by supervisor |

---

## Mga Pwedeng I-integrate sa Amazon Connect

### Salesforce Integration

| Feature | Paano | Benefit |
|---------|-------|---------|
| **Screen Pop** | CTI Adapter — auto-open Salesforce record pag may incoming call | Agent sees customer info immediately |
| **Click-to-Dial** | Call from Salesforce directly | No need to manually dial |
| **Auto-logging** | CTR → Salesforce Activity | All calls auto-logged sa Salesforce |
| **Customer Profiles** | AppFlow sync Salesforce → Connect | Unified customer view sa agent workspace |
| **Case Creation** | Lambda trigger → Salesforce API | Auto-create case from contact |
| **Data Dip** | Contact flow → Lambda → Salesforce query | Personalized IVR based on customer data |

**Setup:** Install Amazon Connect CTI Adapter from Salesforce AppExchange, configure SSO, set up AppFlow for data sync.

### Confluence Integration (Knowledge Base)

| Feature | Paano | Benefit |
|---------|-------|---------|
| **Amazon Q in Connect** | Connect Confluence as data source | AI suggests answers from Confluence articles during live calls |
| **Agent Assist** | Real-time article recommendations | Agents don't need to search manually |
| **Self-service Bot** | Bedrock Agent + Confluence KB | Customers get answers without talking to agent |

**Setup:** Amazon Q in Connect → Add data source → Confluence → Provide URL + credentials → Sync.

### DynamoDB Integration

| Feature | Paano | Benefit |
|---------|-------|---------|
| **Customer Data Lookup** | Contact flow → Lambda → DynamoDB query | Personalized routing based on customer tier |
| **Call Dispositions** | Agent selects disposition → Lambda → DynamoDB | Track outcomes per call |
| **Emergency Routing** | Data table for emergency config | Change routing without editing flows |
| **CSAT Storage** | Survey results → DynamoDB | Centralized survey data |
| **Callback Queue** | Store callback requests → process later | Manage callbacks outside peak hours |

### Other Integrations

| Service | Use Case |
|---------|----------|
| **Amazon Lex** | Chatbot/IVR — natural language understanding for self-service |
| **Amazon Polly** | Text-to-speech — dynamic voice prompts |
| **AWS Lambda** | Custom logic in contact flows — data lookups, calculations, API calls |
| **Amazon S3** | Store recordings, reports, exported data |
| **Amazon QuickSight** | Advanced dashboards and analytics (powered by Amazon Q) |
| **Amazon EventBridge** | Event-driven automation — trigger actions based on contact events |
| **Amazon Pinpoint** | SMS/email campaigns, customer engagement |
| **Amazon Kinesis** | Real-time streaming of CTR data for custom analytics |
| **Step Functions** | Complex workflow orchestration (multi-step processes) |
| **SNS** | Notifications — alert supervisors on SLA breach |
| **Meta/WhatsApp** | Messaging channels via webhook integration |
| **Apple Business Chat** | iOS messaging channel |

---

## Feature Deep Dives

### PIQ and EWT with Callback Offer (Voice)

**Ano ito:** Pag tumawag ang customer at may pila, sinasabi kung pang-ilan siya (PIQ) at gaano katagal ang hintay (EWT). Pag mahaba, ino-offer ang callback.

**Paano i-setup:**

1. **Get Queue Metrics** block sa contact flow — gets `QueueSize` at `EstimatedWaitTime`
2. **Check Contact Attributes** — kung EWT > threshold (e.g., 120 seconds)
3. **Play Prompt** — "Your estimated wait time is X minutes. Press 1 for a callback."
4. **Get Customer Input** — DTMF input (1 = callback, 2 = stay in queue)
5. **Create Callback** — Transfer to callback queue with customer's number

**Benefit:** Customers don't wait on hold. Agents call them back when available.

---

### Chat: PIQ and EWT with Getback Channel Offer

**Ano ito:** Same concept pero for chat. Pag mahaba ang pila, ino-offer na mag-email or tumawag instead.

**Paano i-setup:**

1. Chat contact flow checks queue metrics
2. If EWT > threshold → offer alternatives
3. "Would you like us to email you instead? Or call you back?"
4. If email → Create Task with customer details
5. If callback → Transfer to callback queue

---

### Auto QA and Call Categories

**Ano ito:** Contact Lens automatically evaluates calls based on rules — no manual QA needed.

**Components:**

| Component | Ano ito |
|-----------|---------|
| **Categories** | Rules na nag-de-detect ng specific patterns — "Agent didn't greet customer", "Customer expressed frustration" |
| **Evaluation Forms** | Scorecard template — criteria + weights |
| **Auto Evaluation** | Contact Lens fills the form automatically based on categories |

**Paano i-setup:**

1. Contact Lens → Rules → Create category rules (keywords, sentiment, silence)
2. Evaluations → Create form → Add sections + questions
3. Enable auto-evaluation → Map categories to form questions
4. Results appear automatically per contact

---

### Amazon Connect Workspace (Agent Desktop)

**Ano ito:** Built-in agent desktop — replacement for CCP. More features, more customizable.

| Feature | Ano ito |
|---------|---------|
| **Agent Metrics View** | Real-time personal stats — calls handled, AHT, availability |
| **Recording Controls** | Pause/Resume recording — for sensitive data (credit card, etc.) |
| **Case List** | View and manage open cases assigned to agent |
| **Task List** | View pending tasks — follow-ups, callbacks |
| **Customer Profiles** | See customer history, previous interactions |
| **Amazon Q Assist** | AI-suggested answers during live conversation |
| **Step-by-step Guides** | Guided workflows for common scenarios |

---

### Email Capabilities (Native — 2025+)

**Ano ito:** Agents receive and respond to emails directly in Amazon Connect workspace. No need for separate email tool.

| Feature | Details |
|---------|---------|
| **Intelligent Routing** | Route emails based on content, subject, sender |
| **Auto-categorization** | AI categorizes email intent |
| **Template Responses** | Pre-written responses for common queries |
| **Attachments** | Send/receive file attachments |
| **Threading** | Conversation history maintained |
| **SLA Tracking** | Response time targets per queue |

**Setup:** Amazon Connect → Channels → Email → Configure email address → Create routing rules.

---

### Outbound Campaigns

**Ano ito:** Automated na pag-tawag, SMS, o email sa list ng customers.

| Type | Use Case |
|------|----------|
| **Predictive Dialing** | Auto-dial multiple numbers, connect agent only pag may sumagot |
| **Progressive Dialing** | Dial one at a time, agent ready before dial |
| **Agentless** | Automated message — no agent needed (reminders, surveys) |
| **SMS Campaign** | Bulk SMS — appointment reminders, promotions |
| **Email Campaign** | Bulk email with personalization |

**Paano i-setup:**

1. Create campaign in Amazon Connect
2. Upload contact list (CSV) or integrate with Salesforce
3. Define dialing rules (time windows, retry logic, DNC list)
4. Create contact flow for campaign (script for agents)
5. Start campaign → system auto-dials

---

### CSAT Surveys (Voice/Chat/Email)

**Ano ito:** Post-interaction survey para ma-measure ang customer satisfaction.

**Voice Survey Flow:**

```
Call ends → Transfer to survey flow → 
"How satisfied are you? Press 1-5" → 
Store result in DynamoDB → 
Optional: "Any additional feedback?" (voice recording)
```

**Chat Survey:**

```
Chat ends → Bot sends survey message →
"Rate your experience: 1-5" →
Store in DynamoDB
```

**Best Practice (iCXeed):**
- Lambda function processes survey responses
- DynamoDB stores results with contact ID, agent, queue, score
- QuickSight dashboard for CSAT trends
- Connect Tasks for low scores (auto-assign to supervisor for follow-up)

---

### Data Lake with Amazon QuickSight (powered by Amazon Q)

**Ano ito:** Centralized analytics platform — all contact center data in one place.

**Architecture:**

```
Amazon Connect CTRs → Kinesis Data Stream → S3 Data Lake
Contact Lens results → S3 Data Lake
Agent Events → S3 Data Lake
                    ↓
            Amazon QuickSight
            (powered by Amazon Q)
                    ↓
        Natural language queries:
        "What was our CSAT last week?"
        "Which queue has the longest wait time?"
```

---

### Intelligent Routing (Amazon Q / Nova Sonic)

**Ano ito:** AI-powered routing — instead of simple rules (press 1, press 2), the AI understands what the customer needs and routes accordingly.

**Traditional IVR:**
```
"Press 1 for Sales, Press 2 for Support, Press 3 for Billing"
→ Customer presses wrong number → transferred → frustrated
```

**Intelligent IVR (Nova Sonic):**
```
"Hi, how can I help you today?"
→ Customer says: "I want to change my appointment"
→ AI understands intent: RESCHEDULE
→ Routes to scheduling team directly
→ Or handles it automatically without agent
```

---

### Blacklisting / VIP Whitelisting

**Ano ito:** Control kung sino ang pwede at hindi pwede tumawag.

| Type | Paano | Use Case |
|------|-------|----------|
| **Blacklist** | Check caller ID against DynamoDB blocklist in contact flow | Block harassment, spam callers |
| **VIP Whitelist** | Check caller ID against VIP list → priority routing | Skip queue, direct to senior agent |

**Contact Flow Logic:**

```
Incoming call → Lambda: check DynamoDB →
  If BLOCKED → Play "This number has been blocked" → Disconnect
  If VIP → Set priority → Route to VIP queue (skip regular queue)
  If NORMAL → Regular routing
```

---

### Messaging Channels (WhatsApp, Meta, Apple Business Chat)

**Ano ito:** Customers can message you through their preferred app — WhatsApp, Facebook Messenger, Apple Messages.

**Setup:**
1. Amazon Connect → Channels → Messaging
2. Configure webhook for each platform
3. Create chat contact flow for messaging
4. Messages appear in agent workspace same as regular chat

**Note:** Viber support coming soon (webhook integration).

---

## Paano Mag-setup ng Standard Instance (Step by Step)

### 1. Create Instance

```
AWS Console → Amazon Connect → Create instance
→ Identity: SAML/SSO or Connect-managed
→ Admin user: your-admin@company.com
→ Telephony: Inbound + Outbound enabled
→ Data storage: S3 bucket for recordings, reports
→ Review and create
```

### 2. Claim Phone Numbers

```
Amazon Connect console → Phone numbers → Claim
→ Select country, type (DID or Toll-free)
→ Assign to contact flow
```

### 3. Create Hours of Operation

```
Routing → Hours of operation → Create
→ Name: "Business Hours"
→ Set timezone, days, start/end times
```

### 4. Create Queues

```
Routing → Queues → Create
→ Name: "Sales Voice"
→ Hours of operation: Business Hours
→ Outbound caller ID: your DID number
```

### 5. Create Routing Profiles

```
Users → Routing profiles → Create
→ Name: "General Agent"
→ Add queues: Sales (Priority 1), Support (Priority 2)
→ Set channel concurrency: Voice=1, Chat=3
```

### 6. Create Security Profiles

```
Users → Security profiles → Create
→ Name: "Agent"
→ Permissions: Contact Control Panel, Basic metrics
→ Name: "Supervisor"  
→ Permissions: + Real-time metrics, Recordings, Evaluations
```

### 7. Create Users

```
Users → User management → Add users
→ Name, email, routing profile, security profile
→ Agent hierarchy (team, department)
```

### 8. Build Contact Flows

```
Routing → Contact flows → Create
→ Drag and drop blocks:
  - Set voice → Joanna (Polly)
  - Play prompt → "Welcome to Company X"
  - Get customer input → DTMF or Lex bot
  - Check hours → Business hours?
  - Set queue → Based on input
  - Transfer to queue
```

### 9. Enable Contact Lens

```
Instance settings → Analytics tools → Enable Contact Lens
→ Real-time analytics: ON
→ Post-call analytics: ON
→ Redaction: Enable for sensitive data
```

### 10. Enable Recordings

```
Contact flow → Set recording behavior block
→ Agent and customer: ON
→ IVR: ON (optional)
```

---

## Contact Flow Building Blocks

| Block | Ano ito | Kailan gamitin |
|-------|---------|----------------|
| **Play prompt** | Mag-play ng audio/text | Welcome message, announcements |
| **Get customer input** | Wait for DTMF or speech | Menu selection, collect info |
| **Set contact attributes** | Store data sa contact | Save customer input for later use |
| **Check contact attributes** | If/else based on data | Route based on customer tier, language |
| **Invoke Lambda** | Run custom code | Data lookup, API calls, calculations |
| **Set queue** | Choose which queue | Based on customer input or data |
| **Transfer to queue** | Put in queue | After routing decision |
| **Transfer to phone number** | External transfer | Escalate to external team |
| **Set whisper flow** | Agent-only message | Tell agent which queue/customer type |
| **Set hold flow** | Hold music/messages | While customer waits |
| **Loop** | Repeat a section | Retry on invalid input |
| **Set recording behavior** | Start/stop recording | Pause for sensitive data |
| **Disconnect** | End the call | After survey, after hours |
| **Create task** | Create follow-up task | Assign work to agent |
| **Create case** | Create support case | Track ongoing issues |

---

## Summary Table — Lahat ng Features

| Category | Feature | Status | Priority |
|----------|---------|--------|----------|
| Voice | Standard Instance Config | Foundation | Must Have |
| Voice | PIQ + EWT + Callback | Enhancement | Must Have |
| Chat | PIQ + EWT + Getback Channel | Enhancement | Must Have |
| Chat | Web Widgets (Connect, Lex, Custom) | Channel | Must Have |
| Email | Native Email Handling | Channel | Must Have |
| SMS | Outbound SMS | Channel | Must Have |
| AI | Contact Lens (Auto QA) | Analytics | Must Have |
| AI | Amazon Q Agent Assist | Agent Tool | Must Have |
| AI | Nova Sonic AI IVR | Self-service | Nice to Have |
| AI | Generative AI Summaries | Automation | Must Have |
| WFM | Forecasting + Scheduling | Operations | Must Have |
| Integration | Salesforce CTI + Data Sync | CRM | Must Have |
| Integration | Confluence KB (Amazon Q) | Knowledge | Must Have |
| Integration | DynamoDB (Emergency, CSAT) | Data | Must Have |
| Campaigns | Outbound Voice/SMS/Email | Proactive | Nice to Have |
| Reporting | QuickSight Data Lake | Analytics | Nice to Have |
| Channels | WhatsApp/Meta/Apple | Omnichannel | Future |
| Routing | Intelligent AI Routing | Enhancement | Future |
| Security | Blacklist/VIP Whitelist | Control | Must Have |
