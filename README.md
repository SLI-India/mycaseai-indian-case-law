<p align="center"><img src="assets/logo.png" alt="MyCase.ai.in logo" width="160"></p>

# MyCase.ai.in: Indian Case Law for Claude and ChatGPT (MCP server)

**Understand your legal position before you walk into court.**

Tell MyCase.ai.in your legal problem the way you'd tell a friend, with no legal jargon needed. It searches judgments of the **Supreme Court of India and the High Courts** for the cases that match your situation, then does the reading for you: how similar cases were decided and why, what each side argued, and the strengths and weaknesses they reveal for your position. It works inside **Claude** and **ChatGPT** as a connector (MCP server).

[Connect to Claude](#connect-to-claude) · [Connect to ChatGPT](#connect-to-chatgpt) · [Example questions](docs/example-questions.md) · [FAQ](docs/faq.md) · [Website](https://mycase.ai.in)

---

## Grounded in real judgments

Points are tied to the judgments it found and cited by case number (CNR), so you can look each one up on the public eCourts record. It describes how similar cases were decided rather than giving a win percentage.

## What you can ask it to do

- **Find cases like mine.** Describe your situation and get the Supreme Court and High Court judgments closest to it.
- **Assess my position.** Strengths and weaknesses for your side, what each side argued in similar cases, and how those cases ended.
- **Explain a judgment.** A plain-English summary of any case it found: the facts, the question before the court, and what was decided.
- **See who relied on a judgment.** Which later cases cite it, so you can tell whether courts still follow it.
- **Look up a specific case.** Give the case number (CNR) and read that judgment's details.

## Who uses MyCase.ai.in

| You are | MyCase.ai.in helps you |
|---|---|
| **A member of the public** | You don't need to know the law. Get a clear picture of your legal issue and your position, and see how courts decided matters like yours, so you are better prepared before you meet a lawyer. |
| **A law student or researcher** | Prepare your research, moots and case analyses, and see how courts have actually ruled across courts and decades. |
| **An advocate or law firm** | Find precedents for a brief, check how a High Court reads a section, and prepare for the other side's arguments. |

## Coverage

Supreme Court judgments from 1950, and High Court judgments from 2000 from 24 of the 25 High Courts (the Delhi High Court is not yet included). The collection keeps growing.

## Limitations

MyCase.ai.in is research, **not legal advice**. It only reads; it cannot file anything or contact anyone. It helps you ask better questions and make better-informed decisions, alongside a qualified advocate.

## Areas people ask about

Bail and anticipatory bail · cheque bounce (Section 138 NI Act) · NDPS bail · dowry and Section 498A · divorce and maintenance · property and inheritance disputes · landlord and tenant eviction · consumer complaints and builder delays · contracts and sale of goods · service and employment matters.

---

## What you need

A MyCase.ai.in account, registered at **<https://mycase.ai.in>**. During the beta, new accounts are approved by hand before first use.

## Connect to Claude

1. Open MyCase.ai.in in Claude's connector directory: <https://claude.ai/directory/mycase-indian-legal-cases>.
   Or, inside Claude, go to **Customize → Connectors** and search **"MyCase.ai.in"**.
2. Click **Add** / **Connect** and sign in with your MyCase.ai.in account.

This works in Claude on the web, on mobile and in the Claude Desktop app. [Full steps](docs/connect-claude.md)

## Connect to ChatGPT

1. Open MyCase.ai.in in ChatGPT's app directory.
   Or, inside ChatGPT, go to **Apps** (some accounts show **Plugins**) and search **"MyCase.ai.in"**.
2. Click **Connect** and sign in with your MyCase.ai.in account.

[Full steps](docs/connect-chatgpt.md)

## Official MCP Registry

Also listed on the official MCP Registry as **`in.ai.mycase/mycase`**: [registry entry](https://registry.modelcontextprotocol.io/v0/servers?search=in.ai.mycase).

---

## Try asking

- *"My landlord in Bengaluru wants me out without notice. How have the courts decided cases like mine?"*
- *"I was refused bail under the NDPS Act for a small quantity. What did the courts say in similar cases?"*
- *"A buyer's cheque bounced. What do courts look at under Section 138?"*

[More example questions →](docs/example-questions.md)

## Tips for better results

- **Describe what happened in plain words,** the way you'd tell a friend.
- **Say which State or High Court** your matter is in.
- **Say whose side you are on:** you, or the other party.
- **Include the key facts:** dates, amounts, and what was signed, paid or said.
- **You don't need to name the law.** Describe the facts and let it find the law that applies.
- **Ask follow-up questions,** such as "tell me more about the second case" or "what did the other side argue?"

## Help and feedback

- **Something not working?** [Open an issue](../../issues/new/choose). Please **never post client names, case details or personal information**: issues are public.
- **Account or private questions:** support@mycase.ai.in.
- **Security:** see [SECURITY.md](SECURITY.md).

## About this repository

This repository holds the **documentation and support for MyCase.ai.in**. MyCase.ai.in is a hosted service: its source code is not public, and you don't need to install anything from here.

---

MyCase.ai.in is a product of **Sovereign Legal Intelligence**. MyCase.ai.in is listed in Claude's and ChatGPT's app directories; that does not mean Anthropic or OpenAI endorse it. See [NOTICE.md](NOTICE.md).
