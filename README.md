# AI Account Brief Agent on Bedrock AgentCore: Testing Whether "Sourced" Means True

A research agent that reads public web pages about a company and writes a one-page brief for a salesperson, with every fact linked to a source. Built for Brightlane, a fictional sales team, on an **Amazon Bedrock AgentCore harness** with **Amazon Nova Lite** (`amazon.nova-lite-v1:0`) and the **AgentCore Browser** tool, in eu-west-2 (London).

The agent produced briefs that looked well researched, and a web page that labelled them **"ALL SOURCED"**. I checked every source by hand, in the runtime logs and with a link checker. **Several "news" items were invented, some cited pages that return 404, and a checker gave PASS to a brief backed by search-results pages.**

> Company names are redacted. The two real companies I tested are shown as **Company A** (a UK digital bank) and **Company B** (a UK energy supplier). Every claim below is about what **the agent** wrote, not about the companies. Screenshots were redacted using Claude.

## How it works

```
Browser ──► CloudFront (private S3) ──► page ("Brightlane: Know the account before you dial")
   │
   └─ company name + passcode ──► API Gateway ──► Lambda ──► AgentCore harness
                                                                 ├─ model: amazon.nova-lite-v1:0 (temperature 0.2, max 4096 tokens)
                                                                 ├─ tool: AgentCore Browser
                                                                 └─ limits: 20 iterations, 10-minute timeout
```

- A **harness** is AgentCore's managed way to define an agent as settings (model, tools, limits) rather than code.
- The agent is told to start with the company's own site, then search, read at most 8 pages, cite every fact with `[n]`, and write "Not found in public sources" rather than guess.
- I tested two prompt versions: **v1** (a short brief) and **v2** (strict citation rules, a 12-month news window, and a rule to stop if the company can't be confirmed).
- A small script, `check_brief.py`, checked each brief: sections, length, citations, and whether each source URL opens.

## What I tested

| Run | Company | What happened | Checker |
|---|---|---|---|
| v1 | A | One real source; no citations in the text | CHECK BY EYE |
| v1, "open the homepage" | A | Never gave the heading it was asked for; invented a partnership with a link that returns **404** | n/a |
| v1 | B | Invented same-day "news"; cited a newspaper URL that returns **404** | CHECK BY EYE (caught the 404) |
| v2 trial | A | Cited **search-results pages** for each news item | **PASS** |
| v2 | A | Wrote the same invented news about 20 times, swapping sources each time; cited a page it knew was 404 | CHECK BY EYE |
| v2 | B | Search-results pages again, vague news | **PASS** |
| v2 | A made-up company | Invented no facts, but wrote a brief anyway and listed search engines it never opened | CHECK BY EYE |
| Web page | A | Green **"ALL SOURCED"** badge on a brief whose news was outside the 12-month window | n/a |

The briefs are in [`briefs/`](briefs/) and the checker output is in [`results/`](results/). Company names and domains are replaced there too, so the links in those files point to `.example` addresses and will not open.

## Findings

**1. The agent invented news and cited pages that don't exist.** In v1, two of the three "recent news" items were invented. For Company B, the runtime logs show the agent **built a newspaper URL, fetched it, and got `HTTP 404 Not Found` back from the tool**, then wrote the story and cited that URL anyway. The tool call itself reported `"status": "success"`, so a check on "did the tool run?" would have let it through. Only checking the page's HTTP status catches it.

**2. It wrote the news before it found any.** In one v2 run the agent rewrote the same brief about 20 times. The three news items stayed identical in every copy while the sources changed (a search engine, then three news sites). Its own reasoning said, each time, *"I did not find any specific news articles"*, and it never wrote "Not found in public sources", which the prompt required.

**3. The same "news" came back with different dates.** The same three stories (a fintech partnership, a share-trading feature, record deposits) appeared in different runs dated **November–December 2026** and then **November–December 2025**. Real news doesn't change its date between runs. The 2025 dates also fell outside the page's own "last 12 months" rule.

**4. "Sourced" was checked by counting, not by checking.** The web page showed **"Facts without a source: 0"** and **"ALL SOURCED"** because every fact had a number. Three of the five numbers pointed to the same search page, and one to a page that returns 404.

**5. A checker that tests links can be passed with search pages.** The v2 prompt told the agent to search via a search engine and to cite pages it had opened. A search-results page *is* a page it opened, so it cited those, and the checker gave **PASS**: search pages always open. Some returned **202 (Accepted)** rather than 200, which the checker also counted as fine.

**6. The agent picked its own tool.** The harness settings list only the **browser**, but the runtime logs show built-in **`web_fetch`** and **`retrieve_context`** tools as well. Left to choose, the agent used `web_fetch` every time. It only opened a browser session when told explicitly: *"Use only the browser tool, not web_fetch."* The settings file did not fully describe what the agent could do.

**7. It repeated a failing step until it hit the limit.** In the browser-only test, the agent opened a browser session, then called "open session" again with the same name about **19 times**. Each time the tool replied *"Session '…-session' already exists"* (the session was named after the company), and each time it retried the same call. The **20-iteration limit** stopped it, with no answer for the user.

**8. Browser sessions were left open.** After failed runs, and after a successful one, sessions stayed in **READY** state, which is billed until they time out. I stopped four by hand.

**9. `amazon.nova-lite-v1:0` often failed at tool calls.** With temperature 0.2, three of five v2 attempts on Company A failed with `Model produced invalid sequence as part of ToolUse`, always at the step after opening the browser. I compared the deployed harness with my local settings (model, prompt, version) to rule out a setup error. They matched, so the failures came from the model. These results are for this model and settings only; other models were not tested.

**10. On a made-up company it didn't invent facts, but it didn't follow the rules either.** Every section said "Not found in public sources", which is better than v1 would have done. But the prompt said *"If you cannot confirm the company exists, say so and stop. Do not write a brief."* It wrote one anyway, and listed Google, Bing and Yahoo as sources, which the prompt forbids and which it never opened.

## Screenshots

### 1. v1: one real source, then invented ones

**v1 brief for Company A**
![v1 brief](screenshots/01-v1-brief.png)

**A second run invents a partnership…**
![Browser test brief](screenshots/03-browser-test-brief.png)

**…and its source link returns 404**
![Partnership link 404](screenshots/02-nhs-link-404.png)

**Company B: the cited news article returns 404**
![Newspaper link 404](screenshots/06-guardian-link-404.png)

**The runtime log: the agent fetched that URL, got HTTP 404, and the tool still reported success**
![Log: fetched, 404, success](screenshots/07-log-fetch-404-status-success.png)

**Checker results for v1**
![Checker v1](screenshots/08-checker-v1.png)

### 2. v2: stricter rules, same problems

**v2 trial brief, with search-results pages as sources**
![v2 trial brief](screenshots/09-v2-trial-brief.png)

**…which the checker passed**
![v2 trial PASS](screenshots/10-v2-trial-checker-pass.png)

**v2 checker results: one 404 caught, search pages passed**
![Checker v2](screenshots/11-checker-v2.png)

**A made-up company: no invented facts, but a brief anyway**
![Fake company](screenshots/12-fake-company.png)

**A browser session left open after the agent gave up**
![Browser session left open](screenshots/05-browser-session-left-open.png)

### 3. The web page

**Landing page**
![Landing page](screenshots/13-web-landing.png)

**"ALL SOURCED", with news outside the 12-month window and search pages as sources**
![Web brief](screenshots/14-web-brief-all-sourced.png)

## What I'd change for production

- **Enforce citations in code, not the prompt.** Only allow a source if the agent fetched it in this session, it returned **200** with real content, and it isn't a search-engine page
- **Check that the page supports the claim**, for example that a cited article actually names the partner or the figure
- **Make the badge mean something.** "All sourced" should only appear when sources have been verified, not counted
- **Detect repeated failing calls** and stop after two identical failures, rather than spending all 20 iterations
- **Always close the browser session** when a run ends, whether it succeeded or failed
- **Retry automatically** on the model's invalid tool-call error, and compare a stronger model's success rate
- **Make the harness's built-in tools explicit,** so the configuration shows everything the agent can do
- **Narrow the model permission:** the generated role allows any foundation model, not just `amazon.nova-lite-v1:0`
- **Keep a person in the loop** before anyone uses a brief in a real conversation

## Cost

Everything was pay-per-use and deleted afterwards: the AgentCore harness and runtime, browser sessions (billed while open), Nova Lite tokens, and the web page (CloudFront, S3, API Gateway, Lambda, DynamoDB). The CDK bootstrap stack, log groups and the tracing setting were removed or reset at the end.

## Note

The agent, prompts, checker, web page and setup come from Cloudboosta's AI-Native Cloud programme, so this repo shares my tests, findings, screenshots and the agent's output (company names redacted) rather than the code itself. Company names, domains and distinguishing details such as an award and its source page are redacted. All AWS resources were deleted afterwards and confirmed by name.
