# Aplicativo Mobile - Arquitetura

## Diagrama Geral

```
Mobile App (Expo/React Native)
    |
    v
API Gateway (REST)
    |
    v
Lambda Function (auth_handler.py)
    |
    +---> Cognito User Pool (autenticação)
    +---> DynamoDB - ProfilesTable (perfil do usuário)
    +---> DynamoDB - GarageTable (garagem do usuário)
    +---> DynamoDB - PurchasesTable (compras)
```

## Fluxo de Comunicação

1. O app envia requisições HTTP para a API Gateway
2. A API Gateway roteia para a Lambda `auth_handler.py`
3. A Lambda interpreta o path e executa a operação correspondente
4. Opera no Cognito (auth) ou DynamoDB (dados)
5. Retorna resposta JSON para o app

## Camadas

| Camada | Responsabilidade |
|---|---|
| **App** | Interface, navegação, estados, chamadas de serviço |
| **Services** | Chamadas HTTP à API Gateway |
| **Context** | Estado global (autenticação) |
| **API Gateway** | Roteamento, rate limiting, autorização |
| **Lambda** | Lógica de negócio, operações DynamoDB/Cognito |
| **DynamoDB** | Armazenamento de dados (perfil, garagem, compras) |
| **Cognito** | Autenticação, registro, verificação de email |
