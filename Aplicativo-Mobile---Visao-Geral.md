# Aplicativo Mobile - Visão Geral

## O que é

O ToyotaTech é um aplicativo mobile que permite ao cliente da Toyota acompanhar todas as etapas da compra do seu veículo, desde o pedido até a entrega.

Funcionalidades principais:
- Autenticação (email/senha e Google)
- Cadastro e perfil do usuário
- Acompanhamento de financiamento
- Documentos digitais (nota fiscal, CRLV-e, garantia, manual)
- Programas de recall
- Tracking de produção do veículo em tempo real
- Notificações

## Stack Tecnológica

| Camada | Tecnologia |
|---|---|
| Framework | Expo SDK 54 |
| Navegação | Expo Router v6 (file-based) |
| UI | React Native 0.81 |
| Animações | React Native Reanimated 4.1 |
| Fonte | Afacad (Google Fonts) |
| Ícones | Lucide React Native |
| Armazenamento seguro | Expo SecureStore |
| Autenticação | AWS Cognito (OAuth2 / PKCE) |
| Backend | AWS Lambda (Python) + API Gateway |
| Banco de dados | AWS DynamoDB |
| Linguagem | TypeScript 5.9 |
