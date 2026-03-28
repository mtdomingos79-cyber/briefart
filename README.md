# BriefArt

Gerador automatizado de criativos para Meta Ads via bot Telegram, com fluxo guiado por botões e geração de imagem por IA.

## O problema

Criar criativos para anúncios exige briefing, design e aprovação — um processo lento que depende de múltiplas pessoas. Pequenos negócios não têm equipe ou verba para manter esse fluxo.

## A solução

Bot no Telegram que guia o usuário por um briefing estruturado em etapas (com botões, sem digitar muito) e gera o criativo automaticamente via IA, pronto para subir no Meta Ads.

## Como funciona

```
Usuário inicia o bot
    ↓
Seleciona objetivo (venda / lead / awareness)
    ↓
Informa cidade/região
    ↓
Descreve contexto do negócio
    ↓
Define headline principal
    ↓
Escolhe CTA
    ↓
Seleciona formato (feed / stories / banner)
    ↓
IA gera o criativo
    ↓
Usuário recebe a imagem pronta no Telegram
```

## Arquitetura

```
Telegram Bot API
    ↓
Bot Node.js (webhook)
    ├── SQLite (estado da conversa por usuário)
    ├── Lógica de fluxo com botões inline
    └── Prompt gerado dinamicamente
    ↓
API de geração de imagem (modo gráfico Cloudinary)
    ↓
Imagem entregue no Telegram
```

## Stack

- **Node.js** — runtime do bot
- **Telegram Bot API** — interface de conversação
- **SQLite** — persistência de estado por sessão
- **Cloudinary** — geração e armazenamento de imagens
- **VPS Ubuntu** — hospedagem em produção

## Funcionalidades

- Fluxo 100% guiado por botões inline (sem necessidade de digitar)
- Estado persistido por usuário (pode retomar briefing incompleto)
- Geração de criativo com composição gráfica baseada no brief
- Suporte a múltiplos formatos de anúncio
- Pronto para escalar como SaaS para agências e negócios

## Configuração

```env
TELEGRAM_BOT_TOKEN=seu_token_aqui
CLOUDINARY_CLOUD_NAME=seu_cloud_name
CLOUDINARY_API_KEY=sua_api_key
CLOUDINARY_API_SECRET=seu_api_secret
DATABASE_PATH=./briefart.db
```

## Status

v0.2 em produção — testando geração, refinando perguntas e construindo catálogo de templates.

---

Construído por [Matheus Domingos](https://github.com/mtdomingos79-cyber) — AI Product Operator
