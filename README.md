# WhatsApp Invoice Automation with n8n + AI

Automated workflow that receives invoices through WhatsApp, reads them with AI, checks for duplicates, logs them in Google Sheets and notifies both the sender and the accounting team — with no manual data entry.

> **No manual entry. No duplicates. No errors.**

---

## 🎬 Demo

https://github.com/user-attachments/assets/REPLACE_WITH_VIDEO_LINK

*Drag the demo video (MP4, under 10 MB) into this section while editing the README on GitHub and it will be embedded automatically.*

---

## 💼 The business problem

Many small and mid-sized companies in Latin America receive supplier and expense invoices through WhatsApp. Someone then has to:

- Open each file and type the data into a spreadsheet by hand
- Check whether the invoice was already registered
- Let the sender and the accounting team know it was received

This is slow, error-prone and creates duplicates. This workflow automates the entire process end to end.

---

## ⚙️ How it works

```mermaid
flowchart LR
    A[📱 Customer sends invoice<br/>via WhatsApp] --> B[WAHA webhook]
    B --> C{PDF or image?}
    C -- No --> X[❌ WhatsApp: invalid document]
    C -- Yes --> D[Download file]
    D --> E[🤖 AI extracts invoice data]
    E --> F{Readable invoice?}
    F -- No --> X
    F -- Yes --> G{Already in<br/>Google Sheets?}
    G -- Yes --> Y[ℹ️ WhatsApp: already registered]
    G -- No --> H[📊 Log in Google Sheets]
    H --> I[✅ WhatsApp confirmation]
    H --> J[📧 Email to accounting]
```

The workflow is organized in four blocks:

| Block | Nodes | What it does |
|---|---|---|
| **1. Reception & validation** | Webhook, Prepare data, Anti-loop filter, PDF or image? | Receives the WhatsApp message, ignores the bot's own messages and accepts only PDF or image files |
| **2. AI extraction** | Download file, Base64, Build AI request, Extract data with AI, Parse response, Valid? | Sends the file to OpenAI and gets back structured invoice data in JSON |
| **3. Duplicate control** | Query database, New record?, Log invoice | Looks up the invoice's unique key in Google Sheets and only registers it if it's new |
| **4. Notifications** | WhatsApp replies, Email to accounting | Confirms receipt, warns about duplicates or invalid files, and alerts accounting |

---

## 🧾 Data extracted from each invoice

Built for Guatemala's electronic invoices (FEL), but easily adaptable to other countries:

- Authorization number (used as the unique key)
- Series and invoice number
- Issuer's tax ID (NIT) and name
- Invoice date
- Currency and total amount
- Sender and reception timestamp

If the invoice has no authorization number, the unique key is built from **tax ID + series + number**.

---

## 🛠️ Tech stack

| Tool | Role |
|---|---|
| **n8n** | Workflow orchestration (self-hosted on Railway) |
| **WAHA** | WhatsApp HTTP API (receives messages and sends replies) |
| **OpenAI API** | Reads PDFs and images and extracts the invoice data |
| **Google Sheets** | Invoice database and duplicate check |
| **Gmail** | Email alerts to the accounting team |

---

## 🚀 Setup

1. **Import the workflow**
   In n8n, create a new workflow and import `workflow/whatsapp-invoice-automation.json`.

2. **Configure the `Prepare data` node**
   - `waha_url`: your WAHA instance URL (no trailing slash)
   - `waha_session`: your WAHA session name (default: `default`)
   - `waha_api_key`: your WAHA API key

3. **Create the Google Sheet**
   Add a tab named `Facturas` with these headers in row 1:
   `Clave, Serie, Numero, NIT emisor, Emisor, Fecha factura, Moneda, Total, WhatsApp, Enviado por, Fecha recepcion`
   Then select that sheet in the two Google Sheets nodes.

4. **Add credentials in n8n**
   - OpenAI API key
   - Google Sheets OAuth2
   - Gmail OAuth2

5. **Set the accounting email**
   Replace the recipient in the `Email to accounting` node.

6. **Connect WAHA**
   In your WAHA session, point the webhook to your n8n production URL (`/webhook/waha-facturas`) and enable only the **`message`** event.

7. **Publish the workflow** and send a test invoice from a different phone number.

---

## 💡 Lessons learned

- **Avoid duplicate triggers:** WAHA sends both `message` and `message.any` events. Subscribing only to `message` prevents the workflow from running twice per invoice.
- **Prevent loops:** messages sent by the connected number (`fromMe = true`) are filtered out so the bot never answers itself. Test from a second phone.
- **A direct API call beats an agent here:** extraction is a fixed, predictable task, so a single HTTP request to OpenAI is faster, cheaper and more consistent than an AI agent.
- **Containers and URLs:** when n8n and WAHA run as separate cloud services, media URLs pointing to `localhost` must be rewritten to the public WAHA domain.

---

## 🔮 Possible improvements

- Resolve WhatsApp `@lid` identifiers into real phone numbers
- Accounting approval step with a reply back to the sender
- Monthly expense dashboard in Power BI or Looker Studio
- Support for multiple companies or cost centers
- Storing the original file in Google Drive and linking it in the sheet

---

## 📂 Repository structure

```
├── README.md
├── workflow/
│   └── whatsapp-invoice-automation.json
└── docs/
    └── process-diagram.png
```

---

## 👤 Author

**Marvin Flores** — Finance, business systems and AI automation
Founder of Educación Empresarial Sin Límites (EESL)
🌐 [marvinflores.com.gt](https://marvinflores.com.gt)

*Open to collaborations and automation projects for businesses.*
