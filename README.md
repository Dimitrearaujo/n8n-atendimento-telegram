# 📱 Atendimento Multi-Agentes via Telegram — Google Gemini

> Agente gerente no Telegram que recebe mensagens de texto e **áudio** (com transcrição automática), interpreta a intenção do cliente e delega para o sub-agente especializado correto — financeiro, sucesso do cliente ou suporte.
>
> Feito a partir de aula da Hashtag Treinamentos, com adaptações minhas.

[![n8n](https://img.shields.io/badge/n8n-workflow-orange?logo=n8n)](https://n8n.io)
[![Gemini](https://img.shields.io/badge/Google_Gemini-IA-4285F4?logo=google)](https://ai.google.dev)
[![Telegram](https://img.shields.io/badge/Telegram-Bot-26A5E4?logo=telegram)](https://core.telegram.org/bots)
[![Google Sheets](https://img.shields.io/badge/Google_Sheets-dados-34A853?logo=googlesheets)](https://sheets.google.com)
[![Google Calendar](https://img.shields.io/badge/Google_Calendar-agenda-4285F4?logo=googlecalendar)](https://calendar.google.com)

---

## 📌 O que este sistema faz

Um **Agente Gerente** recebe todas as mensagens do Telegram, transcreve áudios automaticamente e decide qual sub-agente deve responder. Cada sub-agente é especializado em uma área e tem acesso às suas próprias ferramentas.

### Fluxo completo
```
Cliente envia mensagem (texto ou áudio)
    → Gerente transcreve áudio (se necessário)
    → Gerente interpreta intenção com Gemini
    → Delega para o sub-agente correto
    → Responde o cliente no Telegram
```

---

## 🗂️ Workflows incluídos

| Arquivo | Agente | Responsabilidade | Nós |
|---|---|---|---|
| `01-agente-gerente.json` | **Gerente** | Entrada Telegram, transcrição de áudio, roteamento | 13 |
| `02-agente-financeiro.json` | **Financeiro** | Consulta dados financeiros no Google Sheets | 5 |
| `03-agente-sucesso-cliente.json` | **Sucesso do Cliente** | Criação de eventos no Google Calendar | 5 |
| `04-agente-suporte-duvidas.json` | **Suporte** | Responde dúvidas gerais com IA | 4 |

**Total: 27 nós**

---

## 🏗️ Arquitetura

```
Telegram Bot
     │
     ▼
┌──────────────────────────┐
│   01 · Agente Gerente    │
│   ├── Texto → direto     │
│   └── Áudio → Transcreve │
│       (Gemini STT)       │
└───────────┬──────────────┘
            │ ToolWorkflow
   ┌─────────┼──────────────┐
   ▼         ▼              ▼
┌────────┐ ┌──────────┐ ┌────────┐
│  02    │ │   03     │ │   04   │
│Financ. │ │Sucesso   │ │Suporte │
│        │ │Cliente   │ │Dúvidas │
└───┬────┘ └────┬─────┘ └────────┘
    │           │
    ▼           ▼
 Google      Google
 Sheets     Calendar
```

---

## 🔧 Integrações

| Serviço | Uso |
|---|---|
| **Telegram Bot** | Canal de entrada (texto + áudio) |
| **Google Gemini** | LLM de todos os agentes + transcrição de áudio |
| **Google Sheets** | Base de dados financeiros (Agente Financeiro) |
| **Google Calendar** | Criação de eventos e agendamentos (Agente CS) |
| **Memory Buffer** | Contexto de conversa por usuário |

---

## ✅ Pré-requisitos

- [ ] n8n v1.0+ instalado
- [ ] Bot do Telegram criado via [@BotFather](https://t.me/BotFather)
- [ ] Google AI Studio API Key (Gemini)
- [ ] Google Sheets com dados financeiros configurado
- [ ] Google Calendar OAuth2 configurado

---

## ⚙️ Configuração

### 1. Credenciais necessárias

| Nó | Credencial | Como obter |
|---|---|---|
| `Telegram Trigger` + `Send a text message` | Telegram Bot Token | [@BotFather](https://t.me/BotFather) no Telegram |
| Todos os `Google Gemini Chat Model` | Gemini API Key | [aistudio.google.com](https://aistudio.google.com/app/apikey) |
| `Get row(s) in sheet` | Google Sheets OAuth2 | [Google Cloud Console](https://console.cloud.google.com) |
| `Create an event` | Google Calendar OAuth2 | Google Cloud Console |

### 2. Criar o Bot no Telegram

```
1. Abra o Telegram e busque @BotFather
2. /newbot → defina nome e username do bot
3. Copie o token gerado
4. Cole nas credenciais do nó Telegram Trigger no n8n
```

### 3. Configurar o Agente Financeiro

No nó `Get row(s) in sheet`, configure:
- **Spreadsheet ID**: ID da sua planilha (da URL do Google Sheets)
- **Sheet Name**: nome da aba com dados financeiros

Estrutura sugerida da planilha:
```
Data | Descrição | Categoria | Valor | Status
```

### 4. Personalizar os agentes

Cada sub-agente tem um `System Message` editável. Configure:
- **Financeiro**: regras do negócio, categorias de gastos, limites
- **Sucesso do Cliente**: protocolos de onboarding, SLAs de atendimento
- **Suporte**: FAQ, base de conhecimento, procedimentos

### 5. Ordem de importação

```
02 → 03 → 04 → 01
```
Importe os sub-agentes antes do gerente para que os `ToolWorkflow` encontrem os workflows referenciados.

---

## 📊 Métricas do sistema

| Métrica | Valor |
|---|---|
| Total de workflows | 4 |
| Total de nós | 27 |
| LLM | Google Gemini |
| Canal | Telegram |
| Suporte a áudio | Sim (transcrição automática) |
| Agentes especializados | 3 |

---

## 💡 Dicas de personalização

- **Adicionar agente**: crie um novo workflow sub-agente e adicione o nó `ToolWorkflow` no Agente Gerente apontando para ele
- **Trocar canal**: substitua o Telegram Trigger por WhatsApp, Discord ou Slack mantendo a lógica dos sub-agentes
- **Trocar LLM**: substitua o Gemini por OpenAI GPT-4o trocando apenas os nós de modelo em cada agente
- **Histórico**: adicione um nó Google Sheets ao Gerente para registrar todas as interações

---

<details>
<summary>🇺🇸 English</summary>

# 📱 Multi-Agent Telegram Support — Google Gemini

> A manager agent on Telegram that receives text and **audio** messages (with automatic transcription), interprets the customer's intent and delegates to the correct specialized sub-agent — finance, customer success or support.
>
> Built from a Hashtag Treinamentos class, with my own adaptations.

## 📌 What this system does

A **Manager Agent** receives all Telegram messages, automatically transcribes audio and decides which sub-agent should respond. Each sub-agent specializes in one area and has access to its own tools.

### Full flow
```
Customer sends a message (text or audio)
    → Manager transcribes audio (if needed)
    → Manager interprets intent with Gemini
    → Delegates to the correct sub-agent
    → Replies to the customer on Telegram
```

## 🗂️ Included workflows

| File | Agent | Responsibility | Nodes |
|---|---|---|---|
| `01-agente-gerente.json` | **Manager** | Telegram input, audio transcription, routing | 13 |
| `02-agente-financeiro.json` | **Finance** | Queries financial data in Google Sheets | 5 |
| `03-agente-sucesso-cliente.json` | **Customer Success** | Creates events in Google Calendar | 5 |
| `04-agente-suporte-duvidas.json` | **Support** | Answers general questions with AI | 4 |

**Total: 27 nodes**

## 🏗️ Architecture

```
Telegram Bot
     │
     ▼
┌──────────────────────────┐
│   01 · Manager Agent     │
│   ├── Text → direct      │
│   └── Audio → Transcribe │
│       (Gemini STT)       │
└───────────┬──────────────┘
            │ ToolWorkflow
   ┌─────────┼──────────────┐
   ▼         ▼              ▼
┌────────┐ ┌──────────┐ ┌────────┐
│  02    │ │   03     │ │   04   │
│Finance │ │Customer  │ │Support │
│        │ │Success   │ │        │
└───┬────┘ └────┬─────┘ └────────┘
    │           │
    ▼           ▼
 Google      Google
 Sheets     Calendar
```

## 🔧 Integrations

| Service | Use |
|---|---|
| **Telegram Bot** | Input channel (text + audio) |
| **Google Gemini** | LLM for all agents + audio transcription |
| **Google Sheets** | Financial database (Finance Agent) |
| **Google Calendar** | Event and appointment creation (CS Agent) |
| **Memory Buffer** | Per-user conversation context |

## 📊 System metrics

| Metric | Value |
|---|---|
| Total workflows | 4 |
| Total nodes | 27 |
| LLM | Google Gemini |
| Channel | Telegram |
| Audio support | Yes (automatic transcription) |
| Specialized agents | 3 |

</details>

---

[← Back to profile](https://github.com/Dimitrearaujo)
