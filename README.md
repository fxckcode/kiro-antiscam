<div align="center">

# 🛡️ Kiro AntiScam

**Asistente de WhatsApp que detecta estafas en segundos**

[![Hackathon](https://img.shields.io/badge/Hackathon-AWS%20×%20Código%20Facilito-FF9900?style=flat-square&logo=amazonaws&logoColor=white)](https://aws.amazon.com)
[![Kiro](https://img.shields.io/badge/Kiro-Reto%203%20—%20Agentes%20Especializados-6B21A8?style=flat-square)](https://kiro.dev)
[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)](https://www.typescriptlang.org)
[![AWS CDK](https://img.shields.io/badge/AWS%20CDK-FF9900?style=flat-square&logo=amazonaws&logoColor=white)](https://aws.amazon.com/cdk/)
[![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)](https://nextjs.org)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)](https://tailwindcss.com)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](LICENSE)

> ⚠️ Los veredictos son **orientativos**, no asesoramiento bancario, legal ni de seguridad.

</div>

---

## 📋 Tabla de Contenidos

- [Arquitectura](#arquitectura)
- [Estructura del Repo](#estructura-del-repo)
- [Backend: Bot de WhatsApp](#backend-bot-de-whatsapp)
- [Frontend: Landing Page](#frontend-landing-page)
- [Deploy en AWS](#deploy-en-aws)
- [Variables de Entorno](#variables-de-entorno)
- [Seguridad y Privacidad](#seguridad-y-privacidad)
- [Documentación](#documentación)
- [Equipo](#equipo)

---

## Arquitectura

<div align="center">

```mermaid
flowchart LR
    U[📱 Usuario WhatsApp] -->|Envía mensaje| K[Kapso API]
    K -->|Webhook POST| GW[AWS API Gateway]
    GW -->|Autentica firma| WH[Lambda Webhook]
    WH -->|Pseudonimiza + Redacta| SQS[SQS Queue]
    SQS -->|Consume| LP[Lambda Processor]
    LP -->|Rules + VT + RAG + Bedrock| AP[Analysis Pipeline]
    AP -->|Veredicto| LP
    LP -->|Responde| K
    K -->|Resultado| U

    subgraph AWS Cloud
        GW
        WH
        SQS
        LP
        AP
        DDB[(DynamoDB<br/>Consent + Idempotencia)]
        SM[(Secrets Manager)]
        CW[(CloudWatch<br/>Logs + Alarms)]
    end

    WH -.-> DDB
    LP -.-> DDB
    LP -.-> SM
    LP -.-> CW
```

</div>

```
WhatsApp ──→ Kapso ──→ API Gateway ──→ LambdaWebhook ──→ SQS ──→ LambdaProcessor ──→ Kapso ──→ WhatsApp
                               │                                              │
                               │                                              ▼
                               │                                    AnalysisPipeline
                               │                                   ├── Reglas rápidas
                               │                                   ├── VirusTotal
                               │                                   ├── RAG (casos históricos)
                               │                                   └── Bedrock (Claude)
                               │
                          DynamoDB (consentimiento, idempotencia)
                          Secrets Manager (API keys, HMAC secrets)
                          CloudWatch (logs, alarms, budgets)
```

### Flujo

1. **Usuario** reenvía un mensaje sospechoso al número de WhatsApp del bot
2. **Kapso** recibe el mensaje y dispara un webhook
3. **LambdaWebhook** autentica la firma, seudonimiza al usuario, redacta datos sensibles y encola en SQS
4. **LambdaProcessor** consume de SQS, ejecuta el pipeline de análisis y responde por Kapso
5. El **usuario** recibe un veredicto: 🚨 estafa / ⚠️ cuidado / ✅ parece seguro

### Stack tecnológico

| Componente | Tecnología |
|---|---|
| Backend | TypeScript, Node.js 18.18+ |
| Cloud | AWS (API Gateway, Lambda, SQS/DLQ, DynamoDB, Secrets Manager, KMS, CloudWatch) |
| Infraestructura | AWS CDK TypeScript |
| WhatsApp Gateway | Kapso API |
| Análisis | Reglas heurísticas + VirusTotal + AWS Bedrock (Claude Sonnet 4) |
| Testing | Vitest |
| Frontend | Next.js 14 (App Router), TypeScript, Tailwind CSS |
| Package manager | pnpm |
| Despliegue frontend | Vercel-ready |

---

## Estructura del Repo

```
kiro-antiscam/
├── src/                          # Backend — bot de WhatsApp
│   ├── agent/                    # Agentes de análisis (LLM + tools)
│   │   ├── analyze-with-agent.ts # Agente de análisis de estafas
│   │   ├── conversation-prompt.ts # Prompt para agente conversacional
│   │   ├── create-conversation-agent.ts # Agente de conversación
│   │   ├── create-conversation-service.ts # Servicio conversacional
│   │   ├── create-analysis-agent.ts  # Factory del agente de análisis
│   │   ├── system-prompt.ts      # System prompt del bot
│   │   ├── model/                # Proveedores de modelo (Bedrock)
│   │   └── tools/                # Tools del agente (URL reputation, casos, analyze-scam)
│   ├── analysis/                 # Pipeline de detección
│   ├── detection/                # Reglas rápidas de detección
│   ├── domain/                   # Modelos de dominio y tipos
│   ├── kapso/                    # Integración con Kapso API (auth, client, parser, QR)
│   ├── lambda/                   # Handlers de Lambda (webhook, processor)
│   ├── messaging/                # Normalización, consentimiento, redacción, responder
│   ├── ports/                    # Interfaces de puertos (análisis, redacción, URL, conversación)
│   ├── queue/                    # SQS publisher, idempotencia
│   ├── reputation/               # VirusTotal y cache de reputación
│   ├── known-cases/              # RAG de casos históricos
│   └── url/                      # Extracción, fetch seguro, SSRF protection
├── landing/                      # Frontend — landing page (Next.js)
│   ├── app/                      # App Router pages
│   ├── components/               # Componentes UI (Hero, HowItWorks, TryIt, etc.)
│   └── lib/                      # Config
├── infra/                        # AWS CDK (definición completa de infraestructura)
├── scripts/                      # Scripts de prueba y deploy
├── test/                         # Tests unitarios (Vitest)
├── docs/                         # Documentación adicional (SDD, verify-before-deploy)
├── .kiro/                        # Configuración Kiro hackathon
├── .env.example                  # Variables de entorno de ejemplo
├── pnpm-workspace.yaml           # Workspace pnpm
├── PRD.md                        # Product Requirements Document
├── SITEMAP.md                    # Mapa de arquitectura y componentes
├── TASKS.md                      # Desglose de tareas del proyecto
└── UBIQUITOUS_LANGUAGE.md        # Glosario de dominio ubicuo (DDD)
```

---

## Backend: Bot de WhatsApp

### Requisitos

- Node.js 18.18+ y pnpm
- [Opcional] Cuenta de AWS + AWS CLI configurado para deploy

### Instalación y pruebas (local, no requiere AWS)

```bash
pnpm install
pnpm run build      # Compila TypeScript (strict mode)
pnpm test           # Tests unitarios
```

### Scripts disponibles

| Script | Propósito |
|---|---|
| `scripts/get-qr.sh` | Obtener QR para conectar WhatsApp |
| `scripts/whatsapp-send.sh` | Enviar mensaje de prueba |
| `scripts/webhook-with-url.sh` | Simular webhook con URL sospechosa |
| `scripts/set-secrets.sh` | Cargar secrets en AWS Secrets Manager |
| `scripts/webhook-consent.sh` | Simular flujo de consentimiento |
| `scripts/webhook-unprocessable.sh` | Simular mensaje no procesable |

---

## Frontend: Landing Page

Landing page del proyecto, construida con Next.js 14, App Router, TypeScript y Tailwind CSS. Mobile-first y accesible con componentes: Hero, HowItWorks, Steps, TryIt, Privacy, Footer, WhatsAppQR.

### Inicio rápido

```bash
cd landing
pnpm install
pnpm dev            # http://localhost:3000
```

### Build y despliegue

```bash
pnpm build          # Producción
pnpm start          # Servir build
```

Lista para deploy en Vercel con zero config.

---

## Deploy en AWS

```bash
cd infra
pnpm install
npx cdk bootstrap                          # Solo la primera vez por cuenta/región
npx cdk deploy AntiScamBotStack \
  -c antiscambot:enableRoutingToken=true \
  -c antiscambot:kapsoPhoneNumberId=<PHONE_NUMBER_ID>
```

### Post-deploy

```bash
# Cargar secrets reales
export KAPSO_WEBHOOK_SECRET_VALUE="..."
export USER_ID_HMAC_SECRET_VALUE="$(node -e "console.log(require('crypto').randomBytes(32).toString('hex'))")"
export KAPSO_API_KEY_VALUE="..."
./scripts/set-secrets.sh

# Obtener URL del webhook
./scripts/get-webhook-url.sh
```

Luego en el panel de Kapso: crear un webhook tipo **Kapso (events)** con evento **Message received** y pegar la URL.

Detalle completo en [`infra/README.md`](infra/README.md).

---

## Variables de Entorno

### Que aporta el desarrollador (valores reales, nunca al repo)

| Variable | De dónde sale |
|---|---|
| `KAPSO_API_KEY` | Panel de Kapso → Integrations → API keys |
| `KAPSO_PHONE_NUMBER_ID` | ID del número conectado en Kapso |
| `KAPSO_WEBHOOK_SECRET` | Secret key del webhook en Kapso |
| `USER_ID_HMAC_SECRET` | `node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"` |

### Con default (no requiere tocar)

| Variable | Default |
|---|---|
| `KAPSO_API_BASE_URL` | `https://api.kapso.ai/meta/whatsapp/v24.0` |
| `KAPSO_SIGNATURE_HEADER` | `x-webhook-signature` |
| `MESSAGE_MAX_LENGTH` | `4096` |
| `DEFAULT_LOCALE` | `es` |
| `CONSENT_TTL_DAYS` | `30` |
| `LOG_LEVEL` | `info` |

### Las provee el deploy (CDK)

`AWS_REGION`, `SQS_QUEUE_URL`, `CONSENT_TABLE_NAME`, `*_ARN` de secretos, `ENABLE_ROUTING_TOKEN`, `ROUTING_TOKEN_KMS_KEY_ID`.

---

## Seguridad y Privacidad

- **Redacción determinista** de datos sensibles (OTP, tarjetas, CBU, documentos) en el webhook, antes de SQS, logs o persistencia
- El teléfono **nunca** se guarda en claro: se usa `userId` = HMAC-SHA256 del número
- Webhook autenticado por firma HMAC, verificada en tiempo constante
- Routing token cifrado con KMS (opcional)
- Consentimiento explícito antes de analizar; datos con TTL en DynamoDB
- Secretos en AWS Secrets Manager; IAM de mínimo privilegio

---

## Documentación

| Archivo | Contenido |
|---|---|
| [`PRD.md`](PRD.md) | Requisitos del producto, user stories, decisiones técnicas |
| [`SITEMAP.md`](SITEMAP.md) | Mapa de arquitectura, endpoints, flujos, diagramas |
| [`TASKS.md`](TASKS.md) | Desglose de tareas del proyecto |
| [`UBIQUITOUS_LANGUAGE.md`](UBIQUITOUS_LANGUAGE.md) | Glosario de dominio ubicuo (DDD) |
| [`docs/sdd/`](docs/sdd/) | SDD — Spec-Driven Development artifacts |
| [`docs/verify-before-deploy.md`](docs/verify-before-deploy.md) | Checklist de verificación pre-deploy |
| [`infra/README.md`](infra/README.md) | Documentación detallada del deploy |
| [`scripts/README.md`](scripts/README.md) | Scripts de prueba y E2E |
| [`landing/README.md`](landing/README.md) | Documentación de la landing page |

---

## 👥 Equipo

| Rol | Integrante |
|---|---|
| 🔧 Kapso / Infra / Agent pipeline | [![xxgeoremixxx](https://img.shields.io/badge/xxgeoremixxx-181717?style=flat-square&logo=github)](https://github.com/xxgeoremixxx) |
| 🕵️ Análisis / Detección / URLs | [![darksidesad](https://img.shields.io/badge/darksidesad-181717?style=flat-square&logo=github)](https://github.com/darksidesad) |
| 🎨 Landing page / Frontend | [![darksidesad](https://img.shields.io/badge/darksidesad-181717?style=flat-square&logo=github)](https://github.com/darksidesad) |
| 🚀 Fork y mantenimiento | [![fxckcode](https://img.shields.io/badge/fxckcode-181717?style=flat-square&logo=github)](https://github.com/fxckcode) |

---

## 📜 Licencia

MIT — Hecho con 💙 para la comunidad LATAM durante el hackathon AWS × Código Facilito.
