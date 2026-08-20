# Aplicativo Mobile - AWS Backend

## Lambda (auth_handler.py)

Lambda única. Python + boto3. Roteia por path.

**Endpoints:**
- `/auth/check-email` - Verifica email
- `/auth/register` - Cria usuário Cognito
- `/auth/login` - Autentica
- `/auth/verify-email` - Verifica OTP
- `/auth/resend-verification` - Reenvia código
- `/auth/refresh` - Renova tokens
- `/auth/set-password` - Senha para federado
- `/me` - Dados do usuário
- `/profile` - GET/PUT perfil
- `/garage/current` - Garagem
- `/garage/status` - Tracking
- `/garage/resolve` - Vincula garagem
- `/garage/link` - Vincula compra
- `/garage/ingest` - Dados tracking IoT

**Funcionalidades:**
- Pre-sign-up trigger: valida email duplicado, vincula federadas
- Resolução por CPF, gera dados demo se sem compra
- Normalização de tracking IoT

## DynamoDB

| Tabela | PK | Dados |
|---|---|---|
| ProfilesTable | userId | fullName, birthDate, cpf, updatedAt |
| GarageTable | userId | order, vehicle, financing, documents, recalls, tracking |
| PurchasesTable | purchaseId | GSI: email, cpf, orderId, userId, chassi |

## Variáveis de Ambiente

| Variável | Descrição |
|---|---|
| `EXPO_PUBLIC_API_URL` | URL API Gateway |
| `EXPO_PUBLIC_AWS_REGION` | us-east-1 |
| `EXPO_PUBLIC_COGNITO_USER_POOL_ID` | User Pool ID |
| `EXPO_PUBLIC_COGNITO_CLIENT_ID` | App Client ID |
| `EXPO_PUBLIC_COGNITO_DOMAIN` | Cognito Hosted UI |
