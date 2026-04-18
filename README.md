# Privacy-Preserving LLM-driven Social Media OSINT

A step-by-step guide to setting up an LLM-driven social media OSINT workflow using n8n, Apify, Google Gemini, and Ollama.

---

## Table of Contents

1. [Installing & Starting n8n](#1-installing--starting-n8n)
2. [Acquiring API Keys](#2-acquiring-api-keys)
3. [Installing & Setting Up Ollama](#3-installing--setting-up-ollama)
4. [Configuring Credentials in n8n](#4-configuring-credentials-in-n8n)
5. [Importing Workflows](#5-importing-workflows)
6. [Usage](#6-usage)

---

## 1. Installing & Starting n8n

### Install n8n via npm

```bash
npm install -g n8n
```

### Start n8n

```bash
n8n start
```

n8n will be available at `http://localhost:5678` by default. Open this URL in your browser.

### Set Up Your Profile

1. On first launch, you will be prompted to create an **owner account**.
2. Enter your **email address**, **first name**, **last name**, and a secure **password**.
3. Click **Next** to complete the setup.
4. You may be asked whether you want to opt into usage analytics — choose your preference and proceed.

---

## 2. Acquiring API Keys

### Apify API Key

Apify powers the social media scraping actors used in this workflow.

1. Visit [https://console.apify.com/sign-up](https://console.apify.com/sign-up) and create a free account (or log in).
2. Navigate to **Settings → API & Integrations**.
3. Copy your **Personal API Token**.

> 🔗 Direct link: [https://console.apify.com/account/integrations](https://console.apify.com/account/integrations)

---

### Google Gemini API Key

Gemini provides the LLM reasoning layer for the OSINT analysis workflow.

1. Visit [https://aistudio.google.com/app/apikey](https://aistudio.google.com/app/apikey) and sign in with your Google account.
2. Click **Create API Key** and select or create a Google Cloud project.
3. Copy the generated **API key**.

> 🔗 Direct link: [https://aistudio.google.com/app/apikey](https://aistudio.google.com/app/apikey)

---

## 3. Installing & Setting Up Ollama

Ollama runs local LLMs and is used as a secondary inference option in the workflow.

### Install Ollama

Visit [https://ollama.com/download](https://ollama.com/download) and follow the instructions for your operating system, or run:

```bash
# macOS / Linux
curl -fsSL https://ollama.com/install.sh | sh
```

### Pull a Model

```bash
ollama pull llama3
```

### Start the Ollama Server

Ollama starts automatically after installation. To verify it is running:

```bash
ollama serve
```

### Ollama API URL

Once running, Ollama is accessible at:

```
http://<IP Address>:11434
```

> Replace `<IP Address>` with the local or network IP address of the machine running Ollama (e.g. `http://192.168.1.100:11434`). If running locally, you may use `http://localhost:11434`.

---

## 4. Configuring Credentials in n8n

Open n8n at `http://localhost:5678`, then navigate to **Credentials** in the left sidebar and click **Add Credential** for each of the following:

---

### Apify

1. Click **Create New Credential** and search for **Apify**.
2. Enter your **Apify API Token** (copied in Step 2).
3. Click **Save**.

---

### Google Gemini

1. Click **Create New Credential** and search for **Gemini**.
2. Enter your **Gemini API Key** (copied in Step 2).
3. Set the **Host** field to:
   ```
   https://generativelanguage.googleapis.com
   ```
4. Click **Save**.

---

### Ollama

1. Click **Create New Credential** and search for **Ollama**.
2. Enter the **Base URL**, replacing `<IP Address>` with your machine's IP address:
   ```
   http://<IP Address>:11434
   ```
3. Click **Save**.

> ✅ Once saved, use the **Test Connection** button to confirm each credential is working correctly before proceeding.

---

## 5. Importing Workflows

### Workflow 1 — Social Media Scraper

1. In n8n, click **Workflows** in the left sidebar.
2. Click **Create New Workflow**.
3. Click the **⋯ (three dots)** menu in the top-right corner of the editor.
4. Select **Import from File**.
5. Choose the file: `Social Media Scraper.json`
6. Click **Import** and then **Save**.

---

### Workflow 2 — LLM-Driven Social Media OSINT

1. Click **Workflows** → **Create New Workflow** again.
2. Click the **⋯ (three dots)** menu in the top-right corner.
3. Select **Import from File**.
4. Choose the file: `LLM-driven Social Media OSINT.json`
5. Click **Import** and then **Save**.

---

## 6. Usage

Once both workflows are imported and all credentials are connected:

1. Open the **LLM-Driven Social Media OSINT** workflow.
2. Locate the **Chat** trigger node and open the chat interface.
3. **Type your intent** as a natural language message — for example:

   > *"Find recent public posts mentioning [target topic] on Twitter and summarise the key themes."*

4. The end-to-end pipeline will automatically begin:

   - 🔍 **Intent Deconstruction** — The LLM interprets your request and extracts search parameters.
   - 🌐 **Public Information Retrieval** — Apify actors scrape the relevant public social media data.
   - 🧠 **Response Extraction** — Gemini / Ollama analyses the retrieved content and returns a structured OSINT report.

---

> **Note:** Ensure both workflows are **Active** (toggle in the top-right of each workflow) and that all credentials show a successful connection test before running.
