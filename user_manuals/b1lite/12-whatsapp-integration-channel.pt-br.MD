---
Title: Integração WhatsApp (PT-BR)
Tags: whatsapp, integracao, ajuda, portugues
Category: Integrations
---

# Canal de Integração WhatsApp

## Visão Geral

Este documento descreve o processo completo de configuração do canal de integração WhatsApp entre o **4ID** (hub de serviços), a **Plataforma Meta Business** e o **4ERP Lite**, incluindo o fluxo de mensagens de ponta a ponta processado pelo assistente de IA (Nia).

---

## Pré-requisitos

Antes de iniciar a configuração, certifique-se de que os seguintes itens estão disponíveis:

- Acesso ao **Meta Business Manager**: https://business.facebook.com/
- Acesso ao **portal 4ID**: https://4id.azurewebsites.net/
- Acesso ao **4ERP Lite** com permissões de administrador: https://imagine.ananim.com.br:89/
- Acesso ao **Portal de Desenvolvedores Meta**: https://developers.facebook.com/apps/
- Número de telefone registrado em uma conta WhatsApp Business
- E-mail devidamente configurado no 4ERP Lite (utilizado para derivar o endereço de domínio)

---

## Passo 1 — Configuração no Meta Business Manager

### 1.1 Acessar o Gerenciador do WhatsApp

Acesse o **Meta Business Manager** e navegue até:

> **Portfolio empresarial > Todas as ferramentas > Gerenciador do WhatsApp**

https://business.facebook.com/

### 1.2 Modelos de Mensagem

Em **Gerenciar modelos**, é possível:

- Visualizar os modelos pré-aprovados disponíveis
- Criar novos modelos de mensagem (esqueleto de mensagens pré-formatadas)

> **Importante:** Os modelos de mensagem precisam ser aprovados pela Meta antes de poderem ser utilizados. Não cadastre a conta no 4ID antes de os modelos estarem totalmente disponíveis e aprovados na conta Meta.

### 1.3 Números de Telefone

Em **Números de telefone**, você encontrará o número vinculado à conta que será utilizado na integração.

Anote os seguintes valores — eles serão necessários nos próximos passos:

| Campo | Onde encontrar |
|---|---|
| **ID do negócio WABA** | Parâmetro `asset_id` na URL do Gerenciador do WhatsApp |
| **Identificação do número de telefone** | Campo de mesmo nome na tela de números |
| **ID do negócio** | Parâmetro `business_id` na URL |
| **Telefone** | Número responsável por receber e efetuar os envios via webhook |

---

## Passo 2 — Configuração no Portal 4ID

### 2.1 Cadastrar a Conta WhatsApp

Navegue até:

> **Configurações > WhatsApp**

https://4id.azurewebsites.net/

Preencha os seguintes campos:

| Campo | Descrição |
|---|---|
| **Descrição** | Nome único que identifica a conta — de preferência algo descritivo para facilitar a emissão de relatórios ou identificar o parceiro associado |
| **ID do negócio WABA** | Localizado na URL como parâmetro `asset_id` no Gerenciador do WhatsApp |
| **Identificação do número de telefone** | O Phone Number ID exibido na Meta |
| **ID do negócio** | Localizado na URL como parâmetro `business_id` na Meta |
| **Telefone** | Número de telefone responsável pelo envio e recebimento de mensagens via webhook |
| **Country** | Sigla do país daquele número (ex.: `BR`) |
| **Token** | Token gerado ao habilitar o Webhook — sempre solicite um novo token |

### 2.2 Canal de Resposta

Esta seção define as informações da API ou serviço externo que será notificado sempre que houver uma troca de mensagens.

Ao ativar o canal de resposta, informe:

| Campo | Descrição |
|---|---|
| **URL do webhook** | URL com o endpoint que receberá os envios do 4ID |
| **Token do canal de resposta** | Token de autenticação do webhook destino |

> O token deve ser gerado na área **Developers** da Meta:
> https://developers.facebook.com/apps/

### 2.3 Cadastrar Usuários

Após cadastrar a conta WhatsApp, cadastre os usuários associados àquela conta. Após o cadastro, é necessário confirmar a conta enviando o código de verificação para o número daquele usuário.

### 2.4 Verificação de Prontidão

> **Importante:** Cadastrar uma nova conta no 4ID não significa que ela está disponível imediatamente.
>
> A sequência correta é:
> 1. Garantir que tudo esteja correto e que os modelos estejam aprovados na conta Meta
> 2. Somente então realizar o cadastro na plataforma 4ID

---

## Passo 3 — Configuração no 4ERP Lite

### 3.1 Configuração de E-mail (Obrigatória Primeiro)

O e-mail precisa estar devidamente configurado antes de configurar a integração, pois algumas informações como o endereço de domínio são obtidas a partir dessa configuração.

> https://imagine.ananim.com.br:89/index.html#/AccessConfig

### 3.2 Acessar Parâmetros Gerais

Navegue até:

> **Configurações > Parâmetros Gerais > Definições**

https://imagine.ananim.com.br:89/index.html#/settings/generalParamters/definitions

Em seguida, acesse a aba **Integrações**, onde são definidos os parâmetros para que a aplicação se comunique com APIs e serviços externos.

### 3.3 Integração com 4ID

Na seção **4ID Integration**:

1. **Habilite a integração** — o campo Token será exibido
2. Obtenha o token de API no portal 4ID:
   - Acesse o detalhe do usuário que possui a opção **Integração** habilitada
   - Clique em **"Gerar token de acesso"**
   - Exemplo de página do usuário: https://4id.azurewebsites.net/index.html#/userDetail/{userId}
3. Cole esse token no campo **Token API** dentro do 4ERP Lite

### 3.4 Integração com WhatsApp

Após a integração com 4ID estar habilitada:

1. Habilite **"Habilitar WhatsApp"**
2. Preencha os campos exibidos:

| Campo | Descrição |
|---|---|
| **Sigla do país** | Sigla que representa o país daquele telefone (ex.: `BR`) |
| **Telefone de origem** | Telefone cadastrado na conta WhatsApp sem o código do país (ex.: sem o `+55`) |

3. Utilize a opção de **renovação do token** para rotacionar manualmente o token do webhook entre as duas aplicações, sem que seja necessário acesso ao portal 4ID.

---

## Integração Concluída

Com isso feito, a integração com WhatsApp está totalmente configurada e pronta para o uso!

---

## Fluxo de Mensagens

A seguir, o caminho completo de uma mensagem desde o momento em que o usuário a envia no WhatsApp até o retorno da resposta.

```
Usuário (WhatsApp)
     │
     │ 1. Usuário envia uma mensagem
     ▼
Plataforma Meta WhatsApp
     │
     │ 2. Evento de webhook disparado para o 4ID
     ▼
4ID Hub (Publisher)
     │
     │ 3. Mensagem enfileirada na fila de recebimento
     ▼
4ID Hub (Orchestrator)
     │
     │ 4. Mensagem despachada para o endpoint webhook do 4ERP Lite
     ▼
4ERP Lite — EventQueueProcessor
     │
     │ 5. Mensagem recebida e enfileirada para processamento
     ▼
4ERP Lite — Serviço de IA (Nia)
     │
     │ 6. Contexto da conversa montado e prompt enviado ao LLM (Ollama)
     │ 7. Ferramentas MCP invocadas conforme necessário (estoque, vendas, etc.)
     ▼
LLM / Ferramentas MCP (Ollama local)
     │
     │ 8. Resposta gerada e retornada à Nia
     ▼
4ERP Lite — Serviço de IA (Nia)
     │
     │ 9. Resposta formatada e despachada de volta ao 4ID via API
     ▼
4ID Hub (Orchestrator)
     │
     │ 10. Resposta enfileirada na fila de entrega
     ▼
4ID Hub (Publisher)
     │
     │ 11. Resposta enviada para a Plataforma Meta WhatsApp
     ▼
Plataforma Meta WhatsApp
     │
     │ 12. Mensagem entregue ao usuário
     ▼
Usuário (WhatsApp)
```

### Notas Arquiteturais

- **Sistema de filas**: Todo o fluxo é gerenciado por uma arquitetura baseada em filas controlada por um **Publisher** e um **Orchestrator** dentro do hub 4ID. Isso garante entrega confiável e processamento ordenado mesmo sob alto volume.
- **Processamento assíncrono**: A resposta não retorna imediatamente. O usuário deve esperar um breve tempo de processamento, dependendo do tamanho da fila e do tempo de resposta do LLM.
- **Sem conexão direta**: O 4ERP Lite nunca se comunica diretamente com a plataforma WhatsApp da Meta. Todo o tráfego é intermediado pelo hub 4ID.
- **Segurança de tokens**: Dois tokens distintos protegem o fluxo — o token de API do 4ID (utilizado pelo 4ERP Lite para chamar o 4ID) e o token do canal de resposta (utilizado pelo 4ID para autenticar os callbacks enviados ao 4ERP Lite).

---

## Documentação Relacionada

- [Nia — O que posso fazer por você?](NIA_CAPACIDADES.md) — Guia do usuário final: o que perguntar à Nia e exemplos de consulta por domínio
- [Ferramentas MCP — Referência Técnica](../../../../../../docs/MCP_TOOLS.md) — Catálogo completo das ferramentas MCP da Nia: parâmetros, tipos e exemplos de uso
