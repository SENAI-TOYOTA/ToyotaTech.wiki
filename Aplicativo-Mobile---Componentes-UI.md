# Aplicativo Mobile - Componentes UI

## Componentes

### Logo
- Texto "ToyotaTech" ("Toyota" vermelho, "Tech" preto)
- Prop `size` controla tamanho
- Arquivo: `components/Logo.tsx`

### Button
- Variantes: `primary` (vermelho + sombra), `outline` (borda), `ghost` (transparente)
- Efeito sombra deslocada no primary
- Animação press com translateX/Y
- Suporte a ícone + texto
- Adaptação para telas compactas (<= 390px)
- Arquivo: `components/ui/Button.tsx`

### TextInput
- Campo com borda preta
- Ícone opcional à esquerda
- Arquivo: `components/ui/TextInput.tsx`

### SocialButton
- Quadrado 60x60, borda preta
- Recebe imagem como ícone (ex: Google)
- Arquivo: `components/ui/SocialButton.tsx`

### ScreenSectionHeader
- Título (semiBold) + subtítulo (medium)
- Usado em: financing, vehicle-management, profile, profile-setup
- Arquivo: `components/ui/ScreenSectionHeader.tsx`
