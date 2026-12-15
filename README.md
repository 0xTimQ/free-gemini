<div align="center">

<a href="https://github.com/0xTimQ/free-gemini">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.png">
    <img alt="free-gemini: a free, open-source AI agent that works inside Chrome, with your own API key or a local model" src="assets/banner-light.png" width="100%">
  </picture>
</a>

<br/>

[![Cost](https://img.shields.io/badge/the_extension-$0-0e9e6a?style=flat-square)](#-what-is-this)
[![Browsers](https://img.shields.io/badge/browsers-Chrome_%2B_Edge-1F1E1D?style=flat-square&logo=googlechrome&logoColor=white)](#-step-1-check-your-browser)
[![License](https://img.shields.io/badge/extension_license-Apache_2.0-1f7a5a?style=flat-square)](#-license--disclaimer)
[![Stars](https://img.shields.io/github/stars/0xTimQ/free-gemini?style=flat-square&logo=github&color=0e9e6a)](https://github.com/0xTimQ/free-gemini/stargazers)
[![Checked](https://img.shields.io/badge/checked-2026--12--15-1f7a5a?style=flat-square)](#-license--disclaimer)

[![Follow @0xTimQ](https://img.shields.io/badge/Follow-@0xTimQ-000000?style=for-the-badge&logo=x&logoColor=white)](https://x.com/intent/follow?screen_name=0xTimQ)

**[📌 What is it?](#-what-is-this)** &nbsp;·&nbsp;
**[⚡ Short version](#-the-short-version)** &nbsp;·&nbsp;
**[✅ Browser](#-step-1-check-your-browser)** &nbsp;·&nbsp;
**[📥 Install](#-step-2-install-the-extension)** &nbsp;·&nbsp;
**[🔌 Model](#-step-3-connect-a-model)** &nbsp;·&nbsp;
**[🚀 First task](#-step-4-run-your-first-task)** &nbsp;·&nbsp;
**[🛡️ Control](#-step-5-stay-in-control)** &nbsp;·&nbsp;
**[🧯 Fixes](#-troubleshooting)**

<sub>⭐ If this saves you time, star the repo so others can find it, and follow <a href="https://x.com/0xTimQ">@0xTimQ</a> for new free AI tools.</sub>

**Unofficial community guide. Not a Google product and not affiliated with Google.**

</div>

---

## 📌 What is this?

A step-by-step setup guide for a free and open-source **AI agent that works inside your own browser**. You tell it a task in a side panel. It reads the pages, clicks, types and moves between tabs for you. The name of this repo describes the idea: a free browser agent in the spirit of Google's Gemini Agent. You can use a Gemini API key with it, but also many other models. This repo does not contain the extension's code: you install it from the Chrome Web Store, and the guide just makes that easy.

| | |
|---|---|
| **What it does** | Reads pages, clicks, types and moves between tabs to finish a task you describe |
| **Runs in** | Chrome and Edge |
| **Needs** | An API key from a model provider, or a local model |
| **Cloud models** | Anthropic, OpenAI, Google Gemini, AWS Bedrock, OpenRouter, xAI Grok, DeepSeek, Mistral, any OpenAI-compatible endpoint |
| **Local models** | Ollama, LM Studio, and other servers through the OpenAI-compatible option |
| **License** | Apache 2.0, free even for commercial use |
| **Cost** | The extension is **$0**. A local model costs nothing, an API key costs whatever the provider charges |

**Why look at it?**
- 💸 **Free extension:** open source, no subscription
- 🧭 **Works in your own browser:** your tabs, your logins
- 🔒 **Your choice of model:** keys stay in the browser and go only to their provider
- 🛑 **Asks first:** by default it checks with you before it submits, sends, deletes or uploads

**Is this Gemini Agent?** No. It is an independent open-source project, not made by Google, and we have not compared it with Gemini Agent. It gives you a similar kind of help (a browser agent) with your own model.

## ⚡ The short version

1. Open the extension's page in the [Chrome Web Store](https://chromewebstore.google.com/detail/nanobrowser/imbddededgmcgfhfpcjmijokokekbkal) and click **Add to Chrome**.
2. On the welcome page, connect a model provider or a local model.
3. Press **Alt+Shift+N** (or click the toolbar icon) and type a task.

Details below.

## ✅ Step 1: Check your browser

| Browser | Status |
|---|---|
| **Chrome** | Supported |
| **Edge** | Supported |
| Firefox, Safari | Not supported |
| Opera, Arc, Brave and other Chromium browsers | Not tested. It may work, but nobody promises it |

## 📥 Step 2: Install the extension

1. Open the [Chrome Web Store page](https://chromewebstore.google.com/detail/nanobrowser/imbddededgmcgfhfpcjmijokokekbkal).
2. Click **Add to Chrome** and confirm. In Edge, first allow extensions from other stores when Edge asks.

A welcome page opens after the install and helps you connect a model.

## 🔌 Step 3: Connect a model

The extension is free, but it needs a model to think with. Pick one:

| Option | What you need | Cost |
|---|---|---|
| **Cloud provider** (Gemini, OpenAI, Anthropic, OpenRouter and others) | An API key from that provider | Pay per use |
| **Local model** (Ollama, LM Studio, llama.cpp, vLLM) | A server running on your computer | Free, and your pages stay on your machine |

Use the welcome page, or open **Settings → Providers** at any time. Then:

- **The model must support tool calling.** Use **Test models** in Settings to check each model. It marks the ones that cannot be used.
- **Pick the model for each chat** in the side panel, along with how hard it should think.
- **Vision models** can also read screenshots of the page and images you attach.
- **Local models** work best for simple, clear tasks. Give them a context window of 16k tokens or more.
- **Ollama** needs `OLLAMA_ORIGINS` set so the extension is allowed. **LM Studio** needs CORS turned on. The provider card shows how when a request is refused.

Results depend on the model you choose. We have not tested how well it works with any of them.

## 🚀 Step 4: Run your first task

1. Open any page.
2. Click the toolbar icon, or press **Alt+Shift+N**, to open the side panel.
3. Type a task in plain words, for example:

```text
Summarize this page in a few bullet points.
```

```text
Extract the top 10 headlines from this page and save them as a CSV file.
```

Tasks run in their own tab group, so you can run a few side by side and keep browsing. You can attach images or files, save a prompt you use often as a shortcut (type `/`), and save results such as a CSV or a Markdown report to your Downloads folder.

## 🛡️ Step 5: Stay in control

| What the agent does | Ask mode (default) | Auto mode |
|---|---|---|
| Read pages, click links, scroll, move between tabs | Goes ahead | Goes ahead |
| Submit, send, delete or upload | Asks you first | Goes ahead |
| Pay, enter a password or code, grant access | Hands the step to you | Hands the step to you |

- Set rules per site in **Settings → Permissions**: Allow, Ask or Block.
- Press **Stop** at any time to take over.
- The agent reads text on a page as information, not as orders. That helps against pages that try to trick it, but no protection is perfect. Use sites you trust and keep an eye on it.

**Privacy, in plain words.** Pages go only to the model you choose. The extension also sends a daily count of users and usage counts without an ID. These never include your pages or sites.

## 🧯 Troubleshooting

| Problem | What it means | Fix |
|---|---|---|
| A local model request is refused | The local server blocks the extension | Ollama: set `OLLAMA_ORIGINS`. LM Studio: turn on CORS |
| A model cannot be used | It does not support tool calling | Run **Test models** in Settings and pick one that passes |
| The agent does nothing useful with a local model | Small local models struggle with long tasks | Give it simpler tasks, and set a context of 16k tokens or more |
| It did something without asking | Auto mode is on, or the site is set to Allow | Switch back to Ask mode in the settings, or change the site rule |
| It does not work in Firefox or Safari | They are not supported | Use Chrome or Edge |
| Edge will not install it | Edge blocks other stores by default | Allow extensions from other stores when Edge asks |

For mistakes in this guide, [open an issue here](https://github.com/0xTimQ/free-gemini/issues/new).

## 📜 License & disclaimer

The text of this guide and its images: MIT. See [LICENSE](LICENSE). The extension has its own license (Apache 2.0), see its repository.

**Not affiliated with, endorsed by or connected to Google.** "Google", "Chrome", "Gemini" and "Gemini Agent" are trademarks of their owners and are used here only to describe the idea. This is an unofficial community guide. We make no performance or benchmark claims. A browser agent can act on websites for you, so use it at your own risk and keep an eye on what it does.

---

<div align="center">

⭐ **Star this repo if it saved you money** · Found a problem? [Open an issue](https://github.com/0xTimQ/free-gemini/issues/new)

[![Follow @0xTimQ](https://img.shields.io/badge/Follow-@0xTimQ-000000?style=for-the-badge&logo=x&logoColor=white)](https://x.com/intent/follow?screen_name=0xTimQ)

<sub>Made by [@0xTimQ](https://x.com/0xTimQ)</sub>

<sub>Credits: the extension in this guide is <a href="https://github.com/nanobrowser/nanobrowser">Nanobrowser</a>, Apache 2.0 license. Not copied or redistributed here. Facts checked against its README on 2026-12-15</sub>

</div>
