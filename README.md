# n8nautoclinic

Template workflow n8n untuk chatbot AI dan knowledge base Kedota Physiotherapy.

| File | Workflow | Fungsi |
| --- | --- | --- |
| [main-project-kedota-ai-chatbot.json](workflows/main-project-kedota-ai-chatbot.json) | Main Project - Kedota AI Chatbot | Chatbot WhatsApp, handover ke CS lewat Telegram, log ke Google Sheets |
| [kedota-ai-chatbot-app-channel.json](workflows/kedota-ai-chatbot-app-channel.json) | Kedota AI Chatbot - App Channel | Webhook chatbot untuk aplikasi Kedota |
| [etl-pipeline-clinician-rag-knowledge-base.json](workflows/etl-pipeline-clinician-rag-knowledge-base.json) | ETL Pipeline - Clinician RAG Knowledge Base | Form upload dokumen klinis ke MongoDB Atlas Vector Store |
| [clinician-kb-search-tool.json](workflows/clinician-kb-search-tool.json) | Clinician KB - Search Tool | Sub-workflow pencarian di knowledge base klinis |

## Cara impor

1. Di n8n, buat workflow baru, buka menu **⋯**, lalu pilih **Import from File**.
2. Pilih credential untuk setiap node yang memerlukannya. Nilai credential tidak ikut diekspor.
3. Ganti placeholder di bawah ini, lalu publish.

| Placeholder | Isi dengan | Workflow |
| --- | --- | --- |
| `GANTI_DENGAN_TELEGRAM_CHAT_ID` | Chat ID Telegram admin/CS | Main, App Channel, ETL |
| `GANTI_DENGAN_WHATSAPP_PHONE_NUMBER_ID` | Phone Number ID WhatsApp Business | Main |
| `GANTI_DENGAN_GOOGLE_SHEET_ID` | ID Google Sheet untuk log chat | Main |
| `ganti-dengan-path-form` | Path form upload yang sulit ditebak | ETL |

Webhook ID di setiap file sudah diacak, jadi URL form dan webhook berbeda dari instance asal.
