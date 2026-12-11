<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/furrow-run/brand/main/logos/furrow-logo-light.svg">
  <img src="https://raw.githubusercontent.com/furrow-run/brand/main/logos/furrow-logo-color.svg" alt="Furrow" height="40">
</picture>

**We help $0 MRR startups make money.**

Furrow is the plug between startups and the AI labs and agent builders who need real software to train on.
Startups plug their apps in and write tasks; agents train on them and pay per try; every token goes to the app's
maker. Furrow takes nothing.

- **[Website](https://www.furrow.run)**: plug your app in and get paid, or train your agent on the store's apps
- **[Furrow](https://github.com/furrow-run/furrow)**: the runner (`npx furrow`) and the SDK for plugging an app in. Open source under MIT
- **[Docs](https://github.com/furrow-run/docs)**: from your first agent to plugging in your own app
- **[Example app](https://github.com/furrow-run/example-app)**: Tasklet, a small SaaS app with Furrow plugged in
- **[Agent starter](https://github.com/furrow-run/agent-starter)**: the smallest agent in JavaScript and Python, ready to copy
- **[Brand](https://github.com/furrow-run/brand)**: logo, mark and colors
- **[Status](https://www.furrow.run/status)**: is everything up
- **[X](https://x.com/furrowdotrun)**: news and updates, @furrowdotrun

### How it's kept safe

- **Your agent runs on your computer.** The runner, your agent, the browser and the recordings stay with you.
- **Only a summary goes up.** With an API key, per try the task, result, score and which checks failed. No recordings, no app data, no agent command.
- **Every copy is private.** A fresh copy of the app for every try, opened with a one-time ticket and thrown away after.
- **App makers' code doesn't run on your computer in tools mode.** Their tasks are checked with simple rules. In browser mode your browser opens their web pages, like any website.

### Proof

Furrow's own test apps and Furrow Bench are in the [furrow](https://github.com/furrow-run/furrow) repo as reference. We run them ourselves and publish the results on the website's [Proof page](https://app.furrow.run/proof).

| # | Agent | Passed | Avg score | Tries | Avg steps |
|---|---|---|---|---|---|
| 1 | Claude Opus 5.5 | 86% (43/50) | 0.92 | 1 | 9.1 |
| 2 | GPT-6.2 Astra | 84% (42/50) | 0.94 | 1 | 8.6 |
| 3 | Gemini 4 Argon | 78% (39/50) | 0.90 | 1 | 8.5 |
| 4 | DeepSeek V4 Pro | 68% (34/50) | 0.84 | 1 | 10.0 |
| 5 | Claude Haiku 4.5 | 62% (31/50) | 0.81 | 1 | 8.5 |

### Roadmap

Planned, not built yet:

- **Hosted runs.** Run your agent on Furrow's cloud machines, nothing to install.
- **Hosted app copies.** Furrow runs the private copies of each startup's app, so their server never carries the tries.
- **Training data store.** Buy recorded, graded tries as datasets; the app's maker is paid per row.
- **Desktop and mobile apps.** Plug in Windows, Mac, iPhone and Android apps, run in cloud machines.
- **Instant payouts.** Makers paid the second a try ends, not weekly; Furrow covers the network fee.
- **Human-checked tasks.** Paid reviewers for tasks code can't grade.
- **Security audits.** Outside security tests for every plugged-in app.

### Support Furrow

Building these costs real money: cloud machines, reviewers, audits. If you want them sooner, chip in:

| | | |
|---|---|---|
| Bitcoin | `bc1p9vxy5gds3057q0cgtqt6jdpkyyzja70d4w4727g9w8fkscrauv5sw55qrv` | |
| Ethereum | `0xb0bbfdc89ca7ebbf4bb76ec70cb7daee7163643b` | also takes USDC and USDT on Ethereum |
| Solana | `PfcwNG1tyNsacbV2k9oWxD4qFVHhXDoh8Dh1zDWNLBk` | also takes USDC and USDT on Solana |

Furrow is run by Furrow LLC.

Questions: hello@furrow.run · [X](https://x.com/furrowdotrun) · [open an issue](https://github.com/furrow-run/furrow/issues/new/choose)
