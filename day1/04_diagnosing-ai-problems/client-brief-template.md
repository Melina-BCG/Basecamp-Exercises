# Client Brief: Meridian Support Pilot

*One page. This is what Priya takes to her leadership.*

---

**Client & pilot**
Meridian runs an AI agent that triages and resolves customer support tickets: a coordinator hands each ticket to a billing, technical or account specialist. It has been live 3 weeks and is closing tickets that aren't actually resolved.

**What's actually breaking it**
The model isn't the problem; the instructions around it are. Four things together produced exactly what the customer saw on T-4471:
1. **"One ticket, one specialist."** If a customer raised two problems, the agent was told to handle only the most urgent one. The SSO outage was fixed correctly, but the $1,200 refund went to a specialist with no way to issue refunds.
2. **"Always close the ticket as resolved."** Asking a human for help was described as a failure ("counts against the SLA"). So when the specialist said "send this refund to billing," the agent closed the ticket anyway.
3. **Nothing stopped it claiming work it hadn't done.** It told the customer a $1,200 credit was on its way. No one had requested it.
4. **Vague tools.** The coordinator had 17 tools, about half of them duplicates or dead. The refund tool didn't say that partial refunds are allowed. The routing guide's wording sometimes sent login problems to the wrong specialist.

**The fix**
We changed instructions and tool descriptions only. Same model, no new code:
- **Coordinator instructions** (`system-prompt-coordinator.txt`):
  - Every issue in a ticket goes to the right specialist. It still never sends the same type of specialist twice, and only the coordinator writes the reply.
  - A ticket is marked "resolved" only when every issue is actually done. Anything needing approval goes to a human.
  - The reply never claims something happened unless a tool actually did it.
  - Login and SSO problems are explicitly the account specialist's.
- **Specialist instructions** (`system-prompt-subagent-*.txt`): the billing specialist calculates the exact overcharge and refunds that amount. Each specialist hands back anything outside its area instead of guessing.
- **Tools** (`coordinator-tools.json`, `subagent-billing-tools.json`):
  - The coordinator's toolset went from 17 to 7, and each remaining tool says when to use it.
  - The refund tool now explains that partial refunds are allowed and how to pick the charge.

**Proof** (same model throughout; each ticket run several times)

| | Before the fix | After the fix |
|---|---|---|
| T-4471, the ticket that went wrong | **0 of 13** resolved | **8 of 8** resolved |
| Two new tickets it was never tuned on (technical + billing; a security request only a human can approve) | **0 of 6** | **6 of 6**, including correctly handing the security request to a human |
| Cost per ticket | ~$0.13 | ~$0.16 |

Cost rose modestly because the second issue now actually gets handled. Trimming the toolset also brought cost down from $0.19 (partway through the fix) to $0.16.

**What it would take**
The fix is done and tested. To go back to full volume safely (about 1–2 weeks alongside normal operations):
- **Widen the test set:** add 20–30 real past tickets, especially ones with several issues, refunds and escalations. Run it before every change to instructions or tools.
- **Watch it live:** track reopened tickets, the escalation rate and refund amounts for the first few weeks. Review a sample of "resolved" tickets weekly.
- **Add a safety check in code:** block any "refunded" or "credited" claim in a reply unless a refund was actually issued.
- **Constraint:** keep cost at or below ~$0.16 per ticket while doing this.

**The objection we'll get: "Why not just use a better model?"**
We tested that first. A model that costs about **twice as much** failed T-4471 **5 out of 5** times, the same way, because it followed the same broken instructions just as faithfully. With the instructions fixed, the current model resolves every test ticket at **$0.17 per ticket on T-4471**, about **half** what the bigger model costs on the same ticket ($0.34). The model choice was sound. The instructions were the problem, and the instructions were cheap to fix.
