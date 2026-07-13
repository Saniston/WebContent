---
Title: Integração WhatsApp
Tags: whatsapp, integracao, ajuda
Category: Integrations
---

# WhatsApp Integration Channel

## Overview

This document describes the complete setup process for the WhatsApp integration channel between **4ID** (the service hub), **Meta Business Platform**, and **4ERP Lite**, including the end-to-end message flow handled by the AI assistant (Nia).

---

## Prerequisites

Before starting the configuration, ensure the following are in place:

- Access to the **Meta Business Manager**: https://business.facebook.com/
- Access to the **4ID portal**: https://4id.azurewebsites.net/
- Access to **4ERP Lite** with admin permissions: https://imagine.ananim.com.br:89/
- Access to the **Meta Developers Portal**: https://developers.facebook.com/apps/
- A registered phone number linked to a WhatsApp Business account
- Email properly configured in 4ERP Lite (used to derive domain address)

---

## Step 1 — Meta Business Manager Configuration

### 1.1 Access WhatsApp Manager

Navigate to **Meta Business Manager** and go to:

> **Portfolio empresarial > Todas as ferramentas > Gerenciador do WhatsApp**

https://business.facebook.com/

### 1.2 Message Templates

Under **Gerenciar modelos**, you can:

- View available pre-approved templates
- Create new message templates (skeleton of pre-formatted messages)

> **Important:** Message templates must be approved by Meta before they can be used. Do not register the account in 4ID before the templates are fully available and approved in the Meta account.

### 1.3 Phone Numbers

Under **Números de telefone**, you will find the phone number linked to the account that will be used for the integration.

Note the following values — they will be needed in the next steps:

| Field | Where to find |
|---|---|
| **WABA Business ID** | URL parameter `asset_id` in WhatsApp Manager |
| **Phone Number ID** | Field labeled "Identificação do número de telefone" |
| **Business ID** | URL parameter `business_id` |
| **Phone number** | The number responsible for receiving and sending webhook messages |

---

## Step 2 — 4ID Portal Configuration

### 2.1 Register the WhatsApp Account

Navigate to:

> **Configurações > WhatsApp**

https://4id.azurewebsites.net/

Fill in the following fields:

| Field | Description |
|---|---|
| **Descrição** | A unique name that identifies this account — preferably a descriptive name to make it easy to generate reports or identify the associated partner |
| **ID do negócio WABA** | Located in the URL as the `asset_id` parameter in WhatsApp Manager |
| **Identificação do número de telefone** | The Phone Number ID field from Meta |
| **ID do negócio** | Located in the URL as the `business_id` parameter in Meta |
| **Telefone** | The phone number responsible for sending and receiving webhook messages |
| **Country** | Country code abbreviation for that number (e.g., `BR`) |
| **Token** | Token generated when enabling the Webhook — always request a new token |

### 2.2 Reply Channel (Canal de Resposta)

This section defines the external API or service that will be notified whenever a message exchange occurs.

When activating the reply channel, provide:

| Field | Description |
|---|---|
| **URL do webhook** | The endpoint URL that will receive 4ID's message dispatches |
| **Token do canal de resposta** | Authentication token for the destination webhook |

> The token must be generated in the **Meta Developers** area:
> https://developers.facebook.com/apps/

### 2.3 Register Users

After registering the WhatsApp account, register the users associated with that account. After registration, confirm the account by sending the verification code to the user's phone number.

### 2.4 Readiness Check

> **Important:** Registering an account in 4ID does not mean it is immediately available.
>
> The correct sequence is:
> 1. Ensure everything is correctly configured and templates are approved in the Meta account
> 2. Only then register the account in the 4ID platform

---

## Step 3 — 4ERP Lite Configuration

### 3.1 Email Configuration (Required First)

The email must be properly configured before setting up the integration, because information such as the domain address is derived from this configuration.

> https://imagine.ananim.com.br:89/index.html#/AccessConfig

### 3.2 Access General Parameters

Navigate to:

> **Configurações > Parâmetros Gerais > Definições**

https://imagine.ananim.com.br:89/index.html#/settings/generalParamters/definitions

Then go to the **Integrações** tab, where the parameters for communication with external APIs and services are defined.

### 3.3 4ID Integration

Under the **4ID Integration** section:

1. **Enable the integration** — a Token field will appear
2. Obtain the API token from the 4ID portal by:
   - Navigating to the user detail page for a user that has the **Integração** option enabled
   - Clicking **"Gerar token de acesso"**
   - Example user page: https://4id.azurewebsites.net/index.html#/userDetail/{userId}
3. Paste that token into the **Token API** field in 4ERP Lite

### 3.4 WhatsApp Integration

After the 4ID integration is enabled:

1. Enable **"Habilitar WhatsApp"**
2. Fill in the displayed fields:

| Field | Description |
|---|---|
| **Sigla do país** | Country abbreviation for the phone (e.g., `BR`) |
| **Telefone de origem** | The WhatsApp account phone number without the country code (e.g., without `+55`) |

3. Optionally use the **token renewal** option to manually rotate the webhook token between the two applications without needing to access the 4ID portal.

---

## Integration Complete

At this point the WhatsApp integration is fully configured and ready for use.

---

## Message Flow

The following describes the end-to-end journey of a message from the moment a user sends it on WhatsApp until the response arrives back.

```
User (WhatsApp)
     │
     │ 1. User sends a message
     ▼
Meta WhatsApp Platform
     │
     │ 2. Webhook event dispatched to 4ID
     ▼
4ID Hub (Publisher)
     │
     │ 3. Message enqueued in the reception queue
     ▼
4ID Hub (Orchestrator)
     │
     │ 4. Message dispatched to 4ERP Lite webhook endpoint
     ▼
4ERP Lite — EventQueueProcessor
     │
     │ 5. Message received and enqueued for processing
     ▼
4ERP Lite — AI Service (Nia)
     │
     │ 6. Conversation context built and prompt sent to the LLM (Ollama)
     │ 7. MCP tools invoked as needed (stock, sales, etc.)
     ▼
LLM / MCP Tools (local Ollama)
     │
     │ 8. Response generated and returned to Nia
     ▼
4ERP Lite — AI Service (Nia)
     │
     │ 9. Response formatted and dispatched back to 4ID via API
     ▼
4ID Hub (Orchestrator)
     │
     │ 10. Response enqueued in the delivery queue
     ▼
4ID Hub (Publisher)
     │
     │ 11. Response sent to Meta WhatsApp Platform
     ▼
Meta WhatsApp Platform
     │
     │ 12. Message delivered to the user
     ▼
User (WhatsApp)
```

### Key Architectural Notes

- **Queuing system**: The entire flow is governed by a queue-based architecture managed by a **Publisher** and an **Orchestrator** within the 4ID hub. This ensures reliable delivery and ordered processing even under high volume.
- **Asynchronous processing**: The response does not return immediately. The user should expect a short processing delay depending on queue depth and LLM response time.
- **No direct connection**: 4ERP Lite never communicates directly with Meta's WhatsApp platform. All traffic is mediated through the 4ID hub.
- **Token security**: Two separate tokens protect the flow — the 4ID API token (used by 4ERP Lite to call 4ID) and the webhook channel token (used by 4ID to authenticate callbacks to 4ERP Lite).

---

## Related Documentation

- [Nia — What can I do for you?](NIA_CAPACIDADES.md) — End-user guide: what to ask Nia and example queries by domain
- [MCP Tools — Technical Reference](../../../../../../docs/MCP_TOOLS.md) — Complete catalog of Nia's MCP tools: parameters, types, and usage examples
