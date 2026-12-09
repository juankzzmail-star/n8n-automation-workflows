# n8n automation workflows

Production n8n workflows I built for clients, exported and sanitized so they can be imported and read. Node names are in Spanish because that's how the clients' teams work; everything else is documented here in English.

| # | Workflow | What it automates | Stack |
|---|---|---|---|
| 1 | [Case pipeline](#1-case-pipeline-trello--google-docs--zoho-invoice) (4 workflows) | A finance and legal services firm: intake form to Trello card, Zoho contact and quote, legal documents from templates, client email, invoice | Tally, Trello, Google Drive and Docs, Gmail, Zoho Invoice |
| 2 | [LLM contact classifier](#2-llm-contact-classifier-batched) | Classifies a contact database (internal, supplier, client, partner) with local rules first and an LLM in batches of 15 | Google Sheets, OpenAI |
| 3 | [IoT scale quality control](#3-iot-scale-quality-control-esp32) | An ESP32 scale posts weights; n8n checks tolerance, logs inventory and emails a metrology report | ESP32, webhook, Google Sheets, Gmail |
| 4 | [Appointment booking to Bitrix24](#4-website-appointment-booking-to-bitrix24) | Website booking form creates the CRM contact and a timeline note | Webhook, Bitrix24 REST |

## How to import

1. In n8n: **Workflows → Import from file**, pick a JSON from `workflows/`.
2. Create your own credentials for the nodes that need them (they are listed as `... (set your own)`).
3. Replace the placeholders: `GOOGLE_FILE_ID`, `TRELLO_ID`, `YOUR_ZOHO_ORG_ID`, `SUB_WORKFLOW_ID`, `YOUR_PORTAL`, `WEBHOOK_TOKEN`, `someone@example.com`.
4. For the case pipeline, import the two `sub-` workflows first and point the orchestrator's *Execute Workflow* nodes to them.

---

## 1. Case pipeline: Trello → Google Docs → Zoho invoice

**The problem.** A firm that handles credit-report disputes for individuals repeats the same steps for every case: register the intake form, find or create the client in Zoho, quote, fill in three legal documents (contract, power of attorney, anti-money-laundering form), email them and invoice.

**What it does.** Four workflows that follow the case as its Trello card moves between lists:

- **Intake** (`02-intake-...`): a Tally form creates the Trello card, looks the client up in Zoho by email, name and ID number, creates or updates the contact, calculates the fee and creates and activates the Zoho quote. The quote values are written back to the card's custom fields.
- **Orchestrator** (`01-orchestrator-...`): a Trello webhook watches list changes. It only allows valid moves (*New cases → Generate documents → Approved, send to client*); a wrong move gets an error comment on the card instead of silently running. Valid moves call the sub-workflows; right after the documents are generated, it builds and creates the Zoho invoice from the card.
- **Generate documents** (`03-sub-...`): copies the three Google Docs templates, fills more than 40 placeholders from the card (including one row per creditor), exports each to PDF and attaches it to the card.
- **Send to client** (`04-sub-...`): collects the PDFs and the Zoho invoice, emails the client, moves the card and leaves a comment with what was sent.

**Engineering details worth a look**

- Contact deduplication in Zoho (email, name and ID number) before creating anything.
- A number parser that accepts `1500000`, `1,500,000`, `1.500.000` and `1.500.000,75` (Colombian and US formats), and fails loudly when the form has no creditors or an invalid amount.
- Sub-workflows with a single input (`cardId`), so each piece can be tested and re-run on its own.
- The fee scale in the calculator uses **illustrative values**; the client's real fee schedule is private.

<details><summary>Diagrams</summary>

**Orchestrator**

```mermaid
flowchart LR
  n0(["Trello Trigger"])
  n1{{"Ruteador de Acciones"}}
  n2{{"If: Es Movimiento de Lista?"}}
  n3["Error (lista equivocada)"]
  n4{{"Envío Válido (de Generar)"}}
  n5["Error (lista equivocada)1"]
  n6{{"Error (de Nuevos Casos)"}}
  n7{{"Error (de Generar Documentos)"}}
  n8["Call 'SUB - Generar Documentos'"]
  n9["Call 'SUB - Enviar Email Cliente'"]
  n10["Leer Card para Invoice"]
  n11["Preparar Datos Invoice"]
  n12["Buscar Cliente Zoho"]
  n13["Build Invoice con Customer"]
  n14["Crear Invoice Zoho"]
  n0 --> n2
  n1 --> n8
  n2 --> n6
  n2 --> n4
  n2 --> n7
  n2 --> n1
  n4 --> n9
  n6 --> n5
  n7 --> n3
  n8 --> n10
  n10 --> n11
  n11 --> n12
  n12 --> n13
  n13 --> n14
```

**Intake**

```mermaid
flowchart LR
  n0["HTTP - Get Lists"]
  n1["Function - Find List"]
  n2["Create Card"]
  n3["Buscar Email Zoho"]
  n4{{"¿Existe por Email?"}}
  n5["Buscar Nombre Zoho"]
  n6["Higienizador de Datos"]
  n7{{"¿Es Nuevo?"}}
  n8["Crear Cliente Zoho"]
  n9["Unir Flujo"]
  n10["HTTP - Get CustomFields"]
  n11["Function - Build CF"]
  n12{{"If - Has CF"}}
  n13["Code - Calculadora"]
  n14["Crear Cotización Zoho"]
  n15["HTTP - Activar Cotización"]
  n16["Function - Format Table"]
  n17(["Tally Trigger"])
  n18["HTTP - Set CustomField1"]
  n19["Update a card1"]
  n20["Buscar Cedula Zoho"]
  n21{{"Actualizar Email?"}}
  n22["GET Contacto Actual Zoho"]
  n23["Build Updated Contact"]
  n24["PUT Actualizar Contacto Zoho"]
  n0 --> n1
  n1 --> n2
  n2 --> n3
  n3 --> n4
  n4 -->|0| n6
  n4 -->|1| n20
  n5 --> n6
  n6 --> n7
  n7 -->|0| n8
  n7 -->|1| n21
  n8 --> n9
  n9 --> n13
  n10 --> n11
  n11 --> n12
  n12 --> n18
  n13 --> n14
  n13 --> n10
  n14 --> n15
  n15 --> n16
  n16 --> n19
  n17 --> n0
  n20 --> n5
  n21 -->|0| n22
  n21 -->|1| n9
  n22 --> n23
  n23 --> n24
  n24 --> n9
```

**Generate documents**

```mermaid
flowchart LR
  n0["Create an attachment"]
  n1["Create an attachment2"]
  n2["Create an attachment1"]
  n3["Copy SARLAFT"]
  n4["Copia CONTRATO"]
  n5["Copia PODER"]
  n6["SARLAFT NUEVO"]
  n7["CONTRATO NUEVO"]
  n8["PODER NUEVO"]
  n9["Información de la Tarjeta"]
  n10(["When Executed by Another Workflow"])
  n11["Extraer Datos del Cliente"]
  n12["Expandir Entidades"]
  n3 --> n6
  n4 --> n7
  n5 --> n8
  n6 --> n0
  n7 --> n2
  n8 --> n1
  n9 --> n11
  n10 --> n9
  n11 --> n4
  n11 --> n3
  n11 --> n12
  n12 --> n5
```

**Send to client**

```mermaid
flowchart LR
  n0["Datos del cliente"]
  n1["Merge (Principal)"]
  n2{{"If"}}
  n3["Search PODER"]
  n4["Search SARLAFT"]
  n5["Search CONTRATO"]
  n6["Download PODER"]
  n7["Consolidar PODER"]
  n8["Download CONTRATO"]
  n9["Set CONTRATO"]
  n10["Download SARLAFT"]
  n11["Set SARLAFT"]
  n12["Move Card to Sent1"]
  n13["Add Comment1"]
  n14["Gmail1"]
  n15["Error (lista equivocada)3"]
  n16["Get Card Data"]
  n17(["When Executed by Another Workflow"])
  n18["Download Invoice PDF"]
  n19["Set INVOICE"]
  n20["Buscar Contacto Invoice"]
  n21["Buscar Invoices Zoho"]
  n0 --> n5
  n0 --> n4
  n0 --> n3
  n0 --> n1
  n0 --> n20
  n1 --> n2
  n2 -->|0| n14
  n2 -->|1| n15
  n3 --> n6
  n4 --> n10
  n5 --> n8
  n6 --> n7
  n7 --> n1
  n8 --> n9
  n9 --> n1
  n10 --> n11
  n11 --> n1
  n13 --> n12
  n14 --> n13
  n16 --> n0
  n17 --> n16
  n18 --> n19
  n19 --> n1
  n20 --> n21
  n21 --> n18
```

</details>

## 2. LLM contact classifier (batched)

**The problem.** An organization's contact spreadsheets had no consistent category, so partners, suppliers and clients were mixed together.

**What it does.** Reads each sheet, normalizes the columns (names, emails and phones come under different headers in every file), and classifies each contact as internal, supplier, client or partner.

- **Local rules first.** Contacts on a known partners list, or whose description mentions government, chambers of commerce, universities and similar keywords, are classified without calling the model.
- **The rest go to the LLM in batches of 15**, in one prompt per batch with a strict JSON output, then the answers are matched back to each contact by a temporary ID.
- A short wait between batches keeps it under the provider's rate limits.

Rules handle the obvious cases for free, so the LLM only sees the ambiguous ones, and a whole batch costs one call instead of fifteen.

> Note: in the exported version, the merge step still pointed to an LLM node by its old name. I fixed that reference while sanitizing. The rest of the logic is unchanged.

```mermaid
flowchart LR
  n0(["Cuando hago click en Execute"])
  n1["1. Leer Lista Partners"]
  n2["2. Definir Pestañas"]
  n3["3. Loop por Pestañas"]
  n4["4. Leer Pestaña Actual"]
  n5["5. Normalizar Datos"]
  n6["6. El Autobús (Lote de 15)"]
  n7["7. Crear Prompt Grupal"]
  n8{{"8. ¿Hay gente para IA?"}}
  n9["10. Desagrupar y Unir"]
  n10["11. Escribir Lote"]
  n11["Esperar 5s"]
  n12["9. LLM classify batch"]
  n13["OpenAI Chat Model"]
  n0 --> n1
  n1 --> n2
  n2 --> n3
  n3 -->|1| n4
  n4 --> n5
  n5 --> n6
  n6 -->|0| n3
  n6 -->|1| n7
  n7 --> n8
  n8 -->|0| n12
  n8 -->|1| n9
  n9 --> n10
  n10 --> n11
  n12 --> n9
  n13 -.-> n12
  n11 --> n6
```

## 3. IoT scale quality control (ESP32)

**The problem.** Weighings on a scale left no record and gave no alert when a batch drifted out of tolerance.

**What it does.** An ESP32 connected to the scale posts each reading to an n8n webhook, with a code for the button the operator pressed:

- **Quality button:** checks the weight against the standard (50 g ± 2 g) and emails an alert when it's out of tolerance.
- **Inventory button:** appends the reading to Google Sheets.
- **Report button:** computes the mean, the standard deviation and the type A uncertainty over the readings accumulated in the workflow's static data and emails a technical report.

```mermaid
flowchart LR
  n0(["Webhook ESP32"])
  n1{{"Switch por Botón"}}
  n2{{"Evaluador Tolerancia (±2g)"}}
  n3["Alerta Gmail (Calidad)"]
  n4["Registro de Inventario (Sheets)"]
  n5["Cómputo Metrológico Acumulado"]
  n6["Envío Reporte Técnico (Gmail)"]
  n0 --> n1
  n1 -->|0| n2
  n1 -->|1| n4
  n1 -->|2| n5
  n2 --> n3
  n5 --> n6
```

## 4. Website appointment booking to Bitrix24

**The problem.** An optical store needed the appointment requests from its website to land in its CRM.

**What it does.** The website form posts to a webhook; n8n creates the contact in Bitrix24 with the appointment fields and adds a timeline comment so the team sees the request in the contact's history.

```mermaid
flowchart LR
  n0(["Webhook"])
  n1["Bitrix - Crear Contacto"]
  n2["Bitrix - Timeline Comment"]
  n3["Respond to Webhook"]
  n0 --> n1
  n1 --> n2
  n2 --> n3
```

---

## About this repository

These workflows run (or ran) in production for real clients. Before publishing them I removed credentials, webhook IDs, document and board IDs, organization IDs, emails, phone numbers, client names and pinned data, and replaced the client's fee schedule with illustrative values. Every workflow is exported as inactive.

Juan Camilo Martínez · AI Automation Engineer · [LinkedIn](https://www.linkedin.com/in/juan-camilo-mart%C3%ADnez-9131a7379/) · [evidence-kpi-engine](https://github.com/juan-camilo-martinez/evidence-kpi-engine)
