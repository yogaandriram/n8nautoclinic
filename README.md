# Kedota Physiotherapy: n8n AI Chatbot and Knowledge Base

n8n workflow templates that run the Kedota Physiotherapy assistant on WhatsApp and in the Kedota mobile app, plus an internal knowledge base for clinicians. All workflows can also be reached by an MCP client (such as Claude) through n8n's built-in MCP server.

This guide takes you from an empty n8n instance to a tested, published setup.

## Contents

1. [What is in this repository](#1-what-is-in-this-repository)
2. [Architecture](#2-architecture)
3. [Prerequisites](#3-prerequisites)
4. [Shared setup](#4-shared-setup)
5. [Workflow 1: WhatsApp chatbot (Main Project)](#5-workflow-1-whatsapp-chatbot-main-project)
6. [Workflow 2: App Channel](#6-workflow-2-app-channel)
7. [Workflow 3: Clinician knowledge base](#7-workflow-3-clinician-knowledge-base)
8. [Connect the workflows to MCP](#8-connect-the-workflows-to-mcp)
9. [Go-live checklist](#9-go-live-checklist)
10. [Troubleshooting](#10-troubleshooting)
11. [Known limitations](#11-known-limitations)

## 1. What is in this repository

There are three main workflows and one helper sub-workflow that belongs to the third.

| # | File | Workflow name in n8n | Trigger | Purpose |
| --- | --- | --- | --- | --- |
| 1 | [main-project-kedota-ai-chatbot.json](workflows/main-project-kedota-ai-chatbot.json) | Main Project - Kedota AI Chatbot | WhatsApp, Telegram, Form | Answers patients on WhatsApp, hands over to human staff through Telegram, logs chats to Google Sheets, loads the patient knowledge base |
| 2 | [kedota-ai-chatbot-app-channel.json](workflows/kedota-ai-chatbot-app-channel.json) | Kedota AI Chatbot - App Channel | Webhook | Answers logged-in patients in the Kedota app with structured JSON |
| 3 | [etl-pipeline-clinician-rag-knowledge-base.json](workflows/etl-pipeline-clinician-rag-knowledge-base.json) | ETL Pipeline - Clinician RAG Knowledge Base | Form | Cleans, chunks, embeds and stores internal clinical documents |
| 3a | [clinician-kb-search-tool.json](workflows/clinician-kb-search-tool.json) | Clinician KB - Search Tool | Called by another workflow or agent | Semantic search over the documents stored by workflow 3 |

Node names, prompts and user-facing messages are in Indonesian. This guide quotes node names exactly as they appear in the editor.

## 2. Architecture

```mermaid
flowchart LR
  P1[Patient on WhatsApp] --> W1[1. Main Project]
  CS[Human CS on Telegram] <--> W1
  PDF1[Price list and branch info] -->|upload form| W1
  W1 --> GS[(Google Sheets<br/>Log Chat)]
  W1 <--> HS[(MongoDB<br/>handover_sessions)]
  W1 <--> MEM[(n8n in-memory store<br/>vector_store_key)]

  P2[Patient in the app] --> EF[Supabase Edge Function<br/>ai-chat]
  EF <-->|POST /webhook/kedota-app-chat| W2[2. App Channel]
  W2 --> MEM
  W2 <--> AH[(MongoDB<br/>app_chat_histories)]
  W2 -->|handover alert| CS

  ST[Clinical staff] -->|upload form| W3[3. ETL Pipeline]
  W3 --> KB[(MongoDB Atlas<br/>clinician_kb_chunks)]
  W3 --> REG[(MongoDB<br/>clinician_kb_documents)]
  AG[Clinician agent] --> W3A[3a. Search Tool]
  W3A --> KB

  MCP[MCP client] -.-> W1 & W2 & W3 & W3A
```

There are two separate knowledge bases:

| | Patient knowledge base | Clinician knowledge base |
| --- | --- | --- |
| Content | Prices, branches, opening hours, services | SOPs, protocols, guidelines, red flags |
| Loaded by | Upload form in workflow 1 | Upload form in workflow 3 |
| Read by | Workflows 1 and 2 | Workflow 3a |
| Storage | n8n memory, **lost when n8n restarts** | MongoDB Atlas, permanent |

Keep them separate. Internal clinical documents must never be uploaded to the patient form.

## 3. Prerequisites

| Service | Used by | What you need |
| --- | --- | --- |
| n8n | All | A recent version, reachable from the internet over HTTPS. WhatsApp and Telegram cannot deliver webhooks to `localhost`. |
| MongoDB Atlas | All | A cluster and a database user with read/write access. It must be Atlas for workflows 3 and 3a, which use Atlas Vector Search. |
| Google AI Studio | All | A Gemini API key for the `gemini-embedding-2` embedding model |
| OpenAI-compatible LLM provider | 1, 2 | API key and base URL. The templates use the model `qwen3-8-flash` through a provider called Kenari. |
| Telegram | 1, 2, 3 | A bot token from [@BotFather](https://t.me/BotFather) |
| Meta WhatsApp Cloud API | 1 | A Meta app with the WhatsApp product, a WhatsApp Business Account and a phone number |
| Google Sheets | 1 | A Google account that can edit the log spreadsheet |
| Supabase | 2 | An Edge Function that calls the webhook. Its code is **not** in this repository. |

Self-hosting n8n behind a reverse proxy? Set `WEBHOOK_URL` to your public HTTPS address so the trigger URLs are correct.

## 4. Shared setup

### 4.1 Create the credentials

In n8n, create these credentials before importing. You can use any name; the names below match the templates, so they are easier to recognise.

| Name in the templates | n8n credential type | Values | Workflows |
| --- | --- | --- | --- |
| State Management | MongoDB | Atlas connection string **and** database name | 1, 2, 3, 3a |
| Google AI Studio | Google Gemini (PaLM) API | Gemini API key | 1, 2, 3, 3a |
| Kenari | OpenAI | Provider API key, with **Base URL** set to the provider's OpenAI-compatible endpoint | 1, 2 |
| Tes Drop Kedota State | Telegram API | Bot token | 1, 2, 3 |
| Kedota WhatsApp Number | WhatsApp OAuth API (for the trigger) | Meta App ID as Client ID, App Secret as Client Secret | 1 |
| Kedota WhatsApp Number | WhatsApp API (for sending) | Access token and WhatsApp Business Account ID | 1 |
| Google Sheets account | Google Sheets OAuth2 API | Google sign-in | 1 |
| Kedota App Webhook Secret. | Header Auth | See [section 6.1](#61-create-the-shared-secret) | 2 |

Notes:

- In Atlas, add your n8n server's IP address under **Network Access**, or every MongoDB node will time out.
- All workflows must point to the same MongoDB database.
- For WhatsApp, use a permanent system user token with the `whatsapp_business_messaging` and `whatsapp_business_management` permissions. The temporary token from the Meta dashboard expires quickly.

### 4.2 MongoDB collections

| Collection | Created by | Content |
| --- | --- | --- |
| `handover_sessions` | Workflow 1 | Which WhatsApp numbers are currently handled by human staff |
| `app_chat_histories` | Workflow 2 | App chat memory, one session per `app:<conversation_id>` |
| `clinician_kb_chunks` | Workflow 3 | Text chunks, embeddings and metadata |
| `clinician_kb_documents` | Workflow 3 | One registry row per clinical document |

MongoDB creates them on first write. Only `clinician_kb_chunks` needs manual work, because of its vector index ([section 7.1](#71-create-the-vector-search-index)).

### 4.3 Import the workflows

1. Clone or download this repository.
2. In n8n, create a new workflow, open the **⋯** menu and choose **Import from File**.
3. Pick a file from `workflows/`, then save. Repeat for all four files.
4. Open every node with a warning icon and select your own credential. Secret values are never part of the export.

If n8n reports an unknown node or node version, update n8n first.

### 4.4 Replace the placeholders

| Placeholder | Replace with | Where |
| --- | --- | --- |
| `GANTI_DENGAN_TELEGRAM_CHAT_ID` | Telegram chat ID of the admin or CS | **Workflow 1:** `Cek Admin & Parse Perintah` (the `ADMIN_CHAT_IDS` list), `Notif Admin Telegram`, `Teruskan Pesan ke CS`<br>**Workflow 2:** `Notif Admin Telegram (App)`<br>**Workflow 3:** `Notif Admin Telegram (KB)` |
| `GANTI_DENGAN_WHATSAPP_PHONE_NUMBER_ID` | WhatsApp **Phone Number ID** from Meta (not the phone number itself) | **Workflow 1:** `Kirim Balasan CS` |
| `GANTI_DENGAN_GOOGLE_SHEET_ID` | The ID between `/d/` and `/edit` in the spreadsheet URL | **Workflow 1:** `Log Pesan Customer`, `Log Balasan AI`, `Log Info Handover`, `Log Balasan CS` |
| `ganti-dengan-path-form` | A long, hard-to-guess form path | **Workflow 3:** `Form Upload Dokumen Klinis` → Options → Form Path |

To find your Telegram chat ID, publish workflow 1 and send `/id` to the bot. It answers with the ID even before you are registered as an admin.

### 4.5 Set the Telegram parse mode

The Telegram messages in these templates are escaped for HTML, but no parse mode is set, and the n8n Telegram node then falls back to Markdown. A customer name or message containing an unpaired `_` or `*` can make Telegram reject the notification.

In every node that **sends** a Telegram message, choose **Additional Fields → Parse Mode → HTML**:

- Workflow 1: `Balas Hasil Hapus`, `Balas Info`, `Notif Admin Telegram`, `Konfirmasi Terkirim`, `Info Gagal Kirim`, `Teruskan Pesan ke CS`
- Workflow 2: `Notif Admin Telegram (App)`
- Workflow 3: `Notif Admin Telegram (KB)`

## 5. Workflow 1: WhatsApp chatbot (Main Project)

### How it works

**Patient message**

1. `WhatsApp Trigger2` receives the message. `Code in JavaScript2` extracts the name, number and text, and ignores delivery and read receipts.
2. `Log Pesan Customer` writes the message to Google Sheets.
3. `Cek Status Handover1` checks whether the number has a CS session updated in the last 24 hours.
   - **Active session:** the message is forwarded to Telegram and the AI stays silent.
   - **No session:** `AI Agent2` answers, using the patient knowledge base when needed.
4. If the AI returns `CUSTOMER SERVICE`, the workflow opens a CS session, notifies Telegram and tells the patient that staff will reply. Otherwise the AI answer is sent and logged.

**Staff message on Telegram**

| Action | Result |
| --- | --- |
| Reply to a customer notification | Sends the text to that customer on WhatsApp |
| `/balas <number> <message>` | Sends a message to a specific number |
| `/selesai <number>` | Closes the CS session, so the AI answers again |
| `/id` | Shows the chat ID |

Numbers can be written as `0812…`, `812…` or `+62812…`. Each staff reply restarts the 24-hour session window. If no reply is sent for 24 hours, the AI takes over again automatically.

### 5.1 Prepare the Google Sheet

Create a spreadsheet with a tab named exactly `Log Chat` and this header row:

| Waktu | Nomor WA | Nama Customer | Pengirim | Pesan | Status |
| --- | --- | --- | --- | --- | --- |

### 5.2 Configure WhatsApp

1. In your [Meta app](https://developers.facebook.com/apps/), add the WhatsApp product and connect your phone number.
2. Copy the App ID and App Secret into the **WhatsApp OAuth API** credential.
3. Copy the access token and WhatsApp Business Account ID into the **WhatsApp API** credential.
4. Make sure the app is subscribed to your WhatsApp Business Account:

   ```bash
   curl -X POST "https://graph.facebook.com/<API_VERSION>/<WABA_ID>/subscribed_apps" \
     -H "Authorization: Bearer <ACCESS_TOKEN>"
   ```

5. Publish the workflow. n8n registers the webhook with Meta by itself, so there is no verify token to fill in.

Meta allows only **one** WhatsApp trigger per app. Use a second Meta app if you want a separate staging workflow.

### 5.3 Configure the Telegram admins

In `Cek Admin & Parse Perintah`, list every chat that may reply to customers:

```js
const ADMIN_CHAT_IDS = [
  '123456789',
  '987654321',
];
```

Notifications go to the single chat ID set in `Notif Admin Telegram` and `Teruskan Pesan ke CS`. You can use a group ID, but then **every member of that group** can message customers.

A Telegram bot supports one webhook, so do not use this bot in another workflow's Telegram Trigger. Sending with it from workflows 2 and 3 is fine.

### 5.4 Load the patient knowledge base

1. Prepare a text-based PDF or a CSV with prices per city, branch addresses, opening hours, Home Care details and the conditions treated.
2. Publish the workflow, open the `Upload your file here2` node and copy its **Production URL**.
3. Open the URL and upload the file.

The data lives in n8n's memory under the key `vector_store_key`, which workflow 2 also reads. Keep these rules in mind:

- **Upload again after every n8n restart or update.**
- A new upload is **added** to the old data. To replace outdated prices, turn on **Clear Store** in `Insert Data to Store2` before uploading. With it on, each upload replaces everything, so put all content in one file.

### 5.5 Test

| Test | Expected result |
| --- | --- |
| Send "Halo" on WhatsApp | A greeting with the AI disclaimer, and two new rows in the sheet |
| Ask for prices in Malang | Prices that match your uploaded file |
| Send "mau chat sama admin" | A confirmation on WhatsApp and a notification on Telegram |
| Send another WhatsApp message | It appears on Telegram and the AI does not answer |
| Reply to the Telegram notification | The customer receives it, and Telegram shows "✅ Terkirim" |
| Send `/selesai <number>`, then a WhatsApp message | The AI answers again |

## 6. Workflow 2: App Channel

### How it works

The Kedota app never calls n8n directly. It calls the Supabase Edge Function `ai-chat`, which calls this webhook with a shared secret.

1. `Validasi & Susun Prompt` checks the payload, detects the message language and builds the session data.
2. If the patient clearly asks for a human, a fixed reply is returned without calling the AI.
3. Otherwise `Asisten Virtual App` answers, using the shared patient knowledge base and the last 10 exchanges stored in MongoDB.
4. `Normalisasi Balasan` cleans the reply and allows only known actions.
5. If a handover is needed, Telegram is notified. The JSON answer then goes back to the Edge Function.

Load the patient knowledge base in workflow 1 first ([section 5.4](#54-load-the-patient-knowledge-base)). Without it, this workflow has no prices or branch data.

### 6.1 Create the shared secret

1. Generate a random value:

   ```bash
   openssl rand -hex 32
   ```

2. In n8n, create a **Header Auth** credential with Name `X-Kedota-Webhook-Secret` and the random value, then select it in `Webhook App Chat`.
3. Store the same value in Supabase as the secret `N8N_CHAT_WEBHOOK_SECRET`.

Never put this secret in the mobile app.

### 6.2 Request

`POST https://<your-n8n-domain>/webhook/kedota-app-chat`

| Field | Required | Rules |
| --- | --- | --- |
| `channel` | Yes | Must be `"app"` |
| `conversation_id` | Yes | UUID. Reuse it to continue a conversation. |
| `user.id` | Yes | UUID |
| `message` | Yes | 1 to 1000 characters |
| `user.first_name` | No | Defaults to `Pasien` |
| `user.language` | No | `id` or `en`; fallback when the message language is unclear |
| `reply_format` | No | `"wa"` for WhatsApp-style markup; anything else returns plain text |
| `now_wib` | No | Current time as text; n8n fills it in when missing |
| `context.upcoming_appointments` | No | Up to 5 items with `date`, `time`, `tz`, `service_type`, `location`, `status`, `payment_status`, `payment_plan`, `session_count` |

The Edge Function must take `user` and `context` from the authenticated session, not from what the app sends. Otherwise one patient could read another patient's schedule.

### 6.3 Response

```json
{
  "reply": "Baik, Kak Sari. Silakan tekan tombol reservasi di bawah.",
  "handover": false,
  "action": {
    "type": "open_booking",
    "prefill": { "service_type": "Klinik", "city": "Malang", "complaint": "nyeri pinggang" }
  }
}
```

| `action.type` | What the app should do |
| --- | --- |
| `none` | Show the reply only |
| `open_booking` | Show a booking button, pre-filled from the optional `prefill` |
| `open_whatsapp_cs` | Show a button that opens the CS WhatsApp chat (`handover` is `true`) |

| Status | Body | Meaning |
| --- | --- | --- |
| 200 | See above | Success |
| 400 | `{"error":"invalid_input","fields":[...]}` | One or more fields failed validation |
| 403 | n8n error | The secret header is missing or wrong |
| 502 | `{"error":"ai_unavailable"}` | The AI step failed; show a retry message |

The workflow stops after 50 seconds, and it was designed around a 45-second limit in the Edge Function.

### 6.4 Test

Publish the workflow, then run:

```bash
curl -i -X POST "https://<your-n8n-domain>/webhook/kedota-app-chat" \
  -H "Content-Type: application/json" \
  -H "X-Kedota-Webhook-Secret: <YOUR_SECRET>" \
  -d '{
    "channel": "app",
    "conversation_id": "11111111-1111-4111-8111-111111111111",
    "user": { "id": "22222222-2222-4222-8222-222222222222", "first_name": "Sari", "language": "id" },
    "message": "Berapa harga terapi di Malang?",
    "reply_format": "wa"
  }'
```

| Test | Expected result |
| --- | --- |
| The request above | 200 with prices from your file |
| Change `message` to "mau bicara dengan admin" | `handover: true`, `open_whatsapp_cs` and a Telegram alert |
| Change `channel` to `"web"` | 400 with `"fields":["channel"]` |
| Remove the secret header | 403 |

Successful runs are not saved in the execution list, which keeps patient chats out of it. While debugging, change **Workflow settings → Save successful production executions**, then change it back.

## 7. Workflow 3: Clinician knowledge base

### How it works

**Upload (ETL Pipeline)**

1. Staff submit one PDF, TXT, MD or CSV file with its title, category, clinical area, version and effective date.
2. The text is extracted and cleaned. National ID numbers (NIK), emails, phone numbers and medical record numbers are masked.
3. Files with fewer than 200 readable characters are rejected. These are usually scanned PDFs that need OCR first.
4. A file whose content is already registered is skipped as a duplicate.
5. The text is split into 1200-character chunks with a 200-character overlap, embedded with Gemini and saved to `clinician_kb_chunks`.
6. Chunks from the previous version are deleted, the registry is updated and Telegram is notified.

**Search (Search Tool)**

The sub-workflow takes a `query` and an optional `kategori`, and returns the five closest chunks with their title, version, category, effective date and score.

### 7.1 Create the vector search index

1. In Atlas, create the collection `clinician_kb_chunks` in the database used by your MongoDB credential.
2. Create an index of type **Vector Search** on it, named exactly `clinician_kb_vector_index`:

   ```json
   {
     "fields": [
       { "type": "vector", "path": "embedding", "numDimensions": 3072, "similarity": "cosine" },
       { "type": "filter", "path": "audience" },
       { "type": "filter", "path": "category" },
       { "type": "filter", "path": "specialty" }
     ]
   }
   ```

3. Wait until the index is ready to query.

> [!IMPORTANT]
> Use this definition, not the one in the sticky note inside the ETL workflow. The sticky note leaves out `audience`, but the Search Tool always filters on it, and Atlas rejects filters on fields that are not in the index.

`numDimensions` must equal the length of the stored `embedding` array. `gemini-embedding-2` returns 3072 values by default. If you change the embedding model, change it in **both** workflows, rebuild the index and upload every document again.

### 7.2 Protect and publish the form

1. In `Form Upload Dokumen Klinis`, replace the placeholder path and set **Authentication** to Basic Auth. Without it, anyone with the URL can add clinical documents.
2. Publish the workflow and open `https://<your-n8n-domain>/form/<your-form-path>`.
3. Upload a test document and wait for the success page.

### 7.3 Manage documents

| Task | How |
| --- | --- |
| Update a document | Upload the new file with the **same title**. The old chunks are removed after the new ones are saved. |
| Rename a document | Remove the old one first (see below), then upload it with the new title. The same content under a new title is treated as a duplicate. |
| Correct only the metadata | Remove the document, then upload it again. Unchanged content is treated as a duplicate. |
| Remove a document | Delete it from both collections, as shown below |

```js
// mongosh. Look up the doc_id in clinician_kb_documents first. This cannot be undone.
db.clinician_kb_chunks.deleteMany({ doc_id: "kb-your-document-title" })
db.clinician_kb_documents.deleteOne({ doc_id: "kb-your-document-title" })
```

Masking is based on patterns and does not detect patient names or addresses. Remove patient data from documents before uploading.

### 7.4 Connect the Search Tool to a clinician agent

The agent that talks to clinicians is not included in this repository. Publish `Clinician KB - Search Tool`, then attach it as a workflow tool to an n8n Agent, or to an AI Agent node through the **Call n8n Workflow Tool** node:

| Setting | Value |
| --- | --- |
| Tool name | `cari_clinician_kb` |
| Workflow | `Clinician KB - Search Tool` |
| `query` | Filled by the AI: the clinical question or keywords, in Indonesian |
| `kategori` | Filled by the AI: an empty string, or one category spelled exactly as below |

Valid categories: `SOP Klinis`, `Protokol Terapi`, `Clinical Guideline`, `Red Flag & Kontraindikasi`, `Asesmen & Outcome Measure`, `Edukasi & Home Program`.

Instruct the agent to call the tool before every clinical answer, to answer only from the results, to cite the title and version, and to say so when nothing is found. Give access to clinical staff only.

### 7.5 Test

| Test | Expected result |
| --- | --- |
| Upload a text-based PDF | Success page with a chunk count, and a Telegram notification |
| Upload the same file again | "Dokumen identik sudah ada" |
| Upload a new version with the same title | The success page reports replaced chunks |
| Upload a `.docx` or scanned PDF | A clear rejection message |
| Run the Search Tool with `{"query": "red flag nyeri punggung bawah", "kategori": ""}` | `found` above 0, once a relevant document is stored |

## 8. Connect the workflows to MCP

n8n has a built-in MCP server, so an AI client can find, inspect and run these workflows. The chatbot does not need it to work. MCP is for managing and testing.

### 8.1 Enable MCP

1. As an instance owner or admin, open **Instance settings → Instance-level MCP** and select **Enable MCP access**.
2. Open each workflow's **⋯ → Settings** and check that **Available in MCP** is on. It is on in these templates, but confirm it after importing.
3. Copy the **Server URL**. It ends in `/mcp-server/http`.

Menu names vary slightly between n8n versions. See the [official n8n MCP documentation](https://docs.n8n.io/connect/connect-to-n8n-mcp-server).

### 8.2 Connect a client

**Claude (web or desktop):** open **Settings → Connectors**, add a custom connector with the Server URL and approve access in n8n.

**Claude Code:**

```bash
claude mcp add --transport http n8n https://<your-n8n-domain>/mcp-server/http
```

Then run `/mcp` in Claude Code, select `n8n` and sign in. OAuth is recommended over an API key because access can be reviewed and revoked per client.

### 8.3 What you can run

| Workflow | Run through MCP | Notes |
| --- | --- | --- |
| 1. Main Project | Not in production mode | WhatsApp and Telegram triggers are not supported, and the upload form needs a real file from the browser |
| 2. App Channel | Yes, webhook trigger | Send the body from [section 6.2](#62-request) |
| 3. ETL Pipeline | Yes, form trigger | Send the file as `{"fileName", "mimeType", "data"}` in the `dokumen` field, with `data` in Base64 |
| 3a. Search Tool | Not directly in production mode | It has no webhook, form, chat or schedule trigger; the agent calls it |

Example prompts:

- "List my n8n workflows and show which ones are published."
- "Show the latest failed executions of the ETL Pipeline and explain the error."
- "Explain how the handover works in Main Project - Kedota AI Chatbot."

> [!WARNING]
> Every connected client can see all workflows you enabled for MCP and that your account can access. Running a published workflow uses live data and can send real messages. Connect only clients you trust, and review an AI's changes before publishing them.

## 9. Go-live checklist

**Configuration**

- [ ] No `GANTI_DENGAN_` or `ganti-dengan-` placeholder is left in any workflow
- [ ] Every node uses your own credentials
- [ ] Parse Mode is HTML in all eight Telegram sending nodes
- [ ] The vector index includes `audience` and is ready
- [ ] All four workflows are published

**Security and privacy**

- [ ] Both upload forms (workflows 1 and 3) use Basic Auth
- [ ] The webhook secret exists only in n8n and Supabase
- [ ] `ADMIN_CHAT_IDS` lists only current staff
- [ ] The Google Sheet, which contains names, numbers and health complaints, is shared only with people who need it
- [ ] Exported workflow files are checked for IDs and secrets before being committed

**Operations**

- [ ] The patient knowledge base was uploaded after the last n8n restart
- [ ] All tests in sections 5.5, 6.4 and 7.5 pass
- [ ] Someone is responsible for uploading the patient file again after each restart

## 10. Troubleshooting

| Problem | Likely cause | Fix |
| --- | --- | --- |
| The AI says it has no price data, although it did before | n8n restarted and cleared the in-memory store | Upload the patient file again (5.4) |
| The AI quotes old prices | An old file is still in the store | Turn on Clear Store and upload again (5.4) |
| No WhatsApp messages arrive | The workflow is not published, the app is not subscribed to the business account, or another trigger uses the same Meta app | Check section 5.2 |
| The AI does not answer one customer | A CS session is still active | Send `/selesai <number>` on Telegram |
| "Pesan GAGAL terkirim" on Telegram | The customer's last message is more than 24 hours old, which WhatsApp does not allow for free-form messages | Wait for the customer to write, or send an approved template from Meta |
| Telegram error "can't parse entities" | The parse mode is not set | Set Parse Mode to HTML (4.5) |
| "Anda tidak terdaftar sebagai admin/CS" | The chat ID is not in the list | Send `/id` and add the ID to `ADMIN_CHAT_IDS` |
| No rows in Google Sheets, but the chat works | Wrong tab name, headers or credential. Logging errors do not stop the chat. | Check section 5.1 |
| The app gets 502 `ai_unavailable` | The LLM or a tool failed or timed out | Check the failed execution, the API key, the base URL and the model name |
| `Index clinician_kb_vector_index not found` | The index is missing, or is in another database | Repeat section 7.1 |
| `Path 'audience' needs to be indexed as filter` | The index was made from the old definition | Update the index using section 7.1 |
| The Search Tool returns "TIDAK DITEMUKAN" | No documents are stored, the index is still building, or `kategori` does not match exactly | Check the collection and index, then try an empty `kategori` |
| An MCP client cannot open a workflow | MCP is off for the instance or the workflow | Check section 8.1 |

## 11. Known limitations

- **The patient knowledge base is not permanent.** It is held in one n8n process, so it does not suit queue mode with several workers. For heavier use, move it to a persistent vector store in workflows 1 and 2, with its own collection.
- **WhatsApp chat memory is not permanent either.** `Simple Memory2` is cleared on restart. App chat history is stored in MongoDB.
- **The WhatsApp bot reads text only.** During a CS session, images and voice notes are reported on Telegram as non-text messages. Outside a session, the AI receives an empty message.
- **The app handover only alerts staff.** The patient continues on WhatsApp, where workflow 1 answers until a CS session starts.
- **The assistants do not book appointments.** They give information and guide patients to the reservation step.
