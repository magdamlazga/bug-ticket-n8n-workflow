# Bug Reporting Automation in n8n (low-code)

A low-code workflow that takes a bug from a web form to a GitHub issue. AI drafts the ticket, a person reviews it, repeated bugs are added to the existing issue, and urgent bugs trigger a Discord alert.

It is built in [n8n](https://n8n.io/) and uses a local AI model through [Ollama](https://ollama.com/), so there are no AI costs and no subscription.

![Finished bug ticket with severity, steps to reproduce, expected and actual result](images/ticket.png)

## Why it matters

Bug reports often arrive as a raw test log or a one-line message. Someone then has to work out what happened, write it up, judge how serious it is, check whether it is already known and tell the right people. That takes time, and the quality depends on who does it.

This workflow takes over the repetitive part and leaves the decisions to a person:

- **Consistent tickets:** every bug has the same fields, so developers know where to look.
- **Fewer duplicates:** a similar open issue is pointed out before a new one is created.
- **Faster reaction:** Critical and High bugs reach the team chat as soon as they are confirmed.
- **Human control:** AI only writes the draft. Nothing is sent until someone has reviewed it.
- **Private AI:** the model runs on your own computer, so reports are not sent to an AI provider.

## Who can use it

- **QA engineers and testers** who turn failed test runs into tickets.
- **Support and product teams** who report bugs but don't write tickets every day.
- **Small development teams** that track bugs in GitHub and want a simple reporting form.
- **Anyone learning n8n** who wants an example with AI, a human approval step and error handling.

Reporting a bug only takes a web form. Setting up the workflow needs no programming, only n8n, Ollama and, if you want them, GitHub and Discord accounts.

As delivered, it runs on one computer and the form has no login, so add access control before sharing it with a team.

## How it works

```mermaid
flowchart TD
    A[Bug report form] --> B[AI drafts the ticket]
    B --> C[Look for a similar open issue]
    C --> D{{Person reviews the draft}}
    D -->|Create a new issue| E[GitHub issue]
    D -->|Add to the similar issue| F[Comment on the existing issue]
    D -->|Discard| H[Ticket page]
    E -->|Critical or High| G[Discord alert]
    E -->|Medium or Low| H
    G --> H
    F --> H
```

1. **Report:** paste a failed test log or describe a bug in the web form.
2. **Draft:** `llama3.2` writes a title, summary, severity, steps to reproduce, expected and actual result, and likely component. A JSON schema makes it return the same fields every time.
3. **Duplicate check:** the draft is compared with the open GitHub issues, and the closest match is suggested if it is similar enough.
4. **Review:** a person corrects any field and decides what happens. Nothing is sent before that.
5. **Result:** the ticket is created on GitHub, added to the similar issue as a comment, or discarded. New Critical and High bugs are also posted to Discord.

The last page shows the finished ticket with a link to GitHub and a **Copy ticket** button.

The [issues in this repository](https://github.com/magdamlazga/bug-ticket-n8n-workflow/issues) were created with the workflow from made-up test data.

### Screenshots

| 1. Report a bug | 2. Review the draft |
|---|---|
| ![Form for pasting a log or describing a bug](images/form.png) | ![Review page with a possible duplicate and editable fields](images/review.png) |

## Setup

You need n8n and Ollama on the same computer. The workflow was built and tested with n8n 2.50.12.

1. Download the model:
   ```
   ollama pull llama3.2
   ```
2. Start n8n, open http://localhost:5678 and create the local owner login.
3. Create a new workflow, choose **Import from File** in the menu and select `workflow.json`.
4. Publish the workflow.
5. Open http://localhost:5678/form/bug-report-form and submit a bug.

If n8n runs in Docker, change the address in **Write ticket with Ollama** from `127.0.0.1` to `host.docker.internal`.

### Connect GitHub and Discord

The GitHub and Discord steps are switched off in `workflow.json`, so the form, AI draft and review work without any accounts.

1. Create a GitHub fine-grained token for one repository with the **Issues: Read and write** permission, and save it in n8n as a **GitHub API** credential.
2. Open **Get open issues**, **Create GitHub issue** and **Add to existing issue**. In each, select the credential and enter your username and repository.
3. Create a Discord webhook, save it as a **Discord Webhook** credential and select it in **Send Discord alert**.
4. Activate the four steps and publish the workflow again.

Credentials are stored in n8n, not in `workflow.json`.

## Design choices

- **A person decides about duplicates:** I tested whether the small AI model could spot repeated bugs, using 11 new reports (5 repeats, 6 different bugs) against 5 known ones. Comparing with all issues at once, it got 7 right and matched 3 new bugs to the wrong issue. Comparing one by one, it missed every repeat. Simple word matching ranked the right issue first for all 5 repeats, so the workflow uses that, and only as a suggestion.
- **Nothing gets lost:** if the AI fails, the original report goes to the review page to be filled in by hand. If GitHub fails, the ticket is still shown and can be copied.
- **Limited output:** field lengths and total output are capped, because the small model sometimes repeated itself without stopping.
- **Limited memory:** the model uses a 4,096-token context, so it runs on a laptop without a graphics card. Reports over 6,000 characters keep only the first 1,000 and last 5,000 characters, since a failure is usually at the end of a log.
- **Safe output:** special characters are escaped before they reach the page, so HTML inside a log is shown as text and never run.
- **Automatic retry:** the AI step tries a second time if Ollama returns an error.

## Limitations

- A ticket takes roughly 15 to 30 seconds on a laptop processor, and a very long log can take over a minute.
- The small model can misjudge severity or miss details, which is why there is a review step.
- The duplicate check compares words, so it sometimes suggests an unrelated issue, and it can miss a repeat that is described very differently. It looks at the 100 newest open issues.
- The duplicate test was small, and the cut-off was tuned on the same examples.
- A review left open for more than a day expires, and that report has to be submitted again.

## Related project

[bug-ticket-generator](https://github.com/magdamlazga/bug-ticket-generator) is my Python version of the AI drafting step, with a Gradio interface.
