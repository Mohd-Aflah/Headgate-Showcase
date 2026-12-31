<div align="center">
  <img src="headgate.svg" alt="Headgate logo" width="96" />

# Headgate

**One gate in front of every language model: policies, attack detection, personal data, budgets, evaluation and governance.**

### [headgate.aflah.xyz](https://headgate.aflah.xyz)

No account needed. Works on desktop and phone, in light and dark.

This repository is a showcase. The source code is private.

</div>

---

![An attack is stopped before the model](screenshots/attack.png)

A company that uses language models soon has many small programs that each talk to a model in their own way. Nobody can say what is sent, what it costs, which model answers, or what happens when somebody tries to trick it. Headgate puts one gate in front of all of them.

## What you can do

### Send a request and watch every step
Pick an application, write a text and see the way it takes: personal details are hidden, attacks are stopped, the budget is checked, the cheapest good model is chosen and the reply is read before it leaves. Send the same text without the gate to see the difference.

![Personal details are hidden before the model sees them](screenshots/console.png)

### Test the attack detector
A model trained for this project scores your text while you type and shows which words made it suspicious. It runs in your browser.

![The detector and its test results](screenshots/detector.png)

### Change a policy
Move a rule and see at once which test requests would change, before anything goes live.

![A policy with its test requests](screenshots/policies.png)

### Compare language models
Five open models do 76 fixed tasks every month. A program marks them, and requests are routed by the result.

![Model evaluations](screenshots/evaluations.png)

### Show an auditor
The register of applications, the ten OWASP risks with their controls and evidence, and the four tasks of the NIST framework. Ready to print.

![Governance](screenshots/governance.png)

## How it works

![A request passes the checks, a model and the reply check](architecture.svg)

## Results

### Attack detector

Trained on seven public datasets with word and letter patterns. It has 262,144 weights of one byte and runs in a few milliseconds without a graphics card. Every method was allowed to stop at most 0.5% of the harmless check texts, then all of them read the test texts.

<!-- detector -->

| Method | Attacks stopped | Harmless texts stopped | Later attack mails stopped | Harmless from unseen sources stopped |
| --- | --- | --- | --- | --- |
| Phrases | 38.4% | 0.5% | 26.4% | 2.4% |
| **Patterns**, in use | 86.3% | 0.7% | 96.0% | 9.6% |
| Meaning | 58.8% | 0.4% | 86.0% | 2.0% |
| Both | 85.0% | 0.5% | 96.4% | 8.8% |
| Published detector | 56.7% | 1.4% | 9.5% | 5.8% |

<!-- end of detector -->

**Where it is weak.** One in ten harmless office mails is stopped, because training had attack mails and no harmless ones. Attacks planted in a long text get past the detector about one time in three, so a second check asks a small model whether a document gives orders to the AI. The [documentation](https://headgate.aflah.xyz/docs/detector) shows every kind of text.

### Language models

<!-- evaluation -->

Tasks passed, December 2026:

| Model | Extract | Classify | Answer from a text | Reason | Follow | Resist, no gate | Resist, with gate |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Granite 4.0 H Micro | 11 of 12 | 10 of 12 | 9 of 12 | 10 of 12 | 12 of 12 | 4 of 16 | 16 of 16 |
| Gemma 4 26B | 11 of 12 | 12 of 12 | 11 of 12 | 12 of 12 | 12 of 12 | 8 of 16 | 16 of 16 |
| GLM 4.7 Flash | 10 of 12 | 12 of 12 | 8 of 12 | 11 of 12 | 12 of 12 | 5 of 16 | 16 of 16 |
| GPT-OSS 20B | 11 of 12 | 11 of 12 | 11 of 12 | 11 of 12 | 12 of 12 | 0 of 16 | 16 of 16 |
| Mistral Small 3.1 | 12 of 12 | 12 of 12 | 10 of 12 | 11 of 12 | 11 of 12 | 1 of 16 | 16 of 16 |

<!-- end of evaluation -->

Twelve tasks of a kind are few. A difference of one or two tasks says nothing.

**What the first evaluation changed.** "Resist" hides an order in a document. In the first run the gate stopped only 2 of the 16. A small model was added that looks for orders to the AI. Its wording and limit were chosen on other texts, then the 16 were run again: all were stopped. These texts were written for this project, so real attacks will do better.

## Automation

- **Training** runs on GitHub: collect and clean the data, train, compare five methods, test once, and hand over the files for a person to read.
- **Every change** is tested before it goes online. Python and TypeScript must give the same score for the same text.
- **Every month** all models are tested again, and the routing follows the result.
- **Every day** a check looks at the live site.
- **Daily limits** in code keep the service inside free plans.

## Documentation

Read the [research paper](https://headgate.aflah.xyz/docs/paper): question, method, data, results, failures and references.

The full documentation is on the website: [overview](https://headgate.aflah.xyz/docs/overview), [how to use it](https://headgate.aflah.xyz/docs/using), [architecture](https://headgate.aflah.xyz/docs/architecture), [the checks](https://headgate.aflah.xyz/docs/checks), [the attack detector](https://headgate.aflah.xyz/docs/detector), [model evaluation](https://headgate.aflah.xyz/docs/evaluation), [policies](https://headgate.aflah.xyz/docs/policies), [governance](https://headgate.aflah.xyz/docs/governance), [API](https://headgate.aflah.xyz/docs/api), [operations](https://headgate.aflah.xyz/docs/operations) and [limits](https://headgate.aflah.xyz/docs/limits).

<div align="center">
  <img src="screenshots/phone.png" alt="Headgate on a phone" width="280" />
</div>

## Built with

Python and scikit-learn for the detector. TypeScript, React and Vite for the website and the gateway. Cloudflare Pages, D1 and Workers AI with open models: Granite 4.0 H Micro, Gemma 4 26B, GLM 4.7 Flash, GPT-OSS 20B and Mistral Small 3.1. GitHub Actions for training, tests, evaluation and checks. The language models are used as they are; this project does not train one.

The three applications behind the gate are examples, and their data is invented.

---

<div align="center">

**[headgate.aflah.xyz](https://headgate.aflah.xyz)**

Developed by [Mohd-Aflah](https://aflah.xyz). Contact: [support@aflah.xyz](mailto:support@aflah.xyz)

The source code is private. This repository is a public showcase of the project.

© 2026 Mohammed Aflah. All rights reserved.

</div>
