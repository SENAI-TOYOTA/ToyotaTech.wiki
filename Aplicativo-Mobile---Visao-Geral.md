# Aplicativo Mobile - Visão Geral

## O que é

O ToyotaTech é um aplicativo mobile que permite ao cliente da Toyota acompanhar todas as etapas da compra do seu veículo, desde o pedido até a entrega.

Funcionalidades principais:
- Autenticação (email/senha e Google OAuth2 PKCE via Cognito Hosted UI)
- Cadastro, verificação OTP e perfil do usuário
- Acompanhamento de financiamento
- Documentos digitais (nota fiscal, CRLV-e, garantia, manual)
- Programas de recall
- Tracking de produção do veículo em tempo real (via TrackingTable)

## Stack Tecnológica

> Versões conferidas em `apps/mobile/package.json` do branch `develop` em 2026-11-15.

| Camada | Tecnologia |
|---|---|
| Framework | Expo SDK 58 (`expo` ^58.0.20) |
| Navegação | Expo Router `~58.0.27` (file-based) |
| UI | React Native 0.88.0 |
| Runtime React | React 19.3.0 |
| Animações | React Native Reanimated 4.7.1 |
| Fonte | Afacad (Google Fonts) |
| Ícones | Lucide React Native |
| Armazenamento seguro | Expo SecureStore |
| Autenticação | AWS Cognito (OAuth2 / PKCE, trigger PreSignUp) |
| Backend | AWS Lambda Python 3.12 (4 funções) + API Gateway HTTP API (SAM) |
| Banco de dados | AWS DynamoDB (5 tabelas, inclui rate limit) |
| Layer comum | layers/common (responses, cognito, cognito_users, ratelimit, ingest_key, ddb, validation, auth) |
| Rate limit | HTTP API throttle + token bucket /auth/* → 429 |
| Linguagem | TypeScript 6.0.3 |

## Arquitetura Resumida

Mobile (Expo) → HTTP API (CORS) → 4 Lambdas por domínio → Cognito / DynamoDB via Layer comum.

Tabelas: AuthRateLimitTable (pk + TTL), ProfilesTable (userId), GarageTable (userId + GSI chassi-index), PurchasesTable (purchaseId + GSIs email/cpf/orderId/userId), TrackingTable (vehicleId + timestamp).

Backend técnico: [Serverless](Backend-Serverless) · [Rate Limiting](Backend-Rate-Limiting) · [Testes](Backend-Testes) · [Operação](Backend-Operacao)
