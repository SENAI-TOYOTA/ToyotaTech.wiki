# Aplicativo Mobile - Componentes UI

## Componentes

### Logo
- Texto "ToyotaTech" ("Toyota" vermelho #EB0A1E, "Tech" preto)
- Prop `size` controla tamanho
- Arquivo: `components/Logo.tsx`

### Button
- Variantes: `primary` (vermelho + sombra deslocada), `outline` (borda preta), `ghost` (transparente)
- Animação press com translateX/Y (Reanimated)
- Suporte ícone + texto
- Adaptação telas compactas (<= 390px)
- Arquivo: `components/ui/Button.tsx`

### TextInput
- Campo borda preta, sem prop `icon` (removida na limpeza - 0 usos)
- Arquivo: `components/ui/TextInput.tsx`

### SocialButton
- Quadrado 60x60, borda preta
- Recebe `source` imagem (ex: `google-icon.png`)
- Arquivo: `components/ui/SocialButton.tsx`

### ScreenSectionHeader
- Título (Afacad_600SemiBold) + subtítulo (Afacad_500Medium)
- Usado em: financing, vehicle-management, profile, profile-setup
- Arquivo: `components/ui/ScreenSectionHeader.tsx`

### InteractivePressable
- `Pressable` com feedback de escala no press
- Usado em: `home.tsx` (cards de destaque)
- Arquivo: `components/ui/InteractivePressable.tsx`

### VehicleFallback
- Imagem de fallback quando a foto do veículo não carrega
- Usado em: `tracking.tsx`
- Arquivo: `components/ui/VehicleFallback.tsx`

> Os dois acima foram adicionados à lista em 2026-10-08; já existiam no código e estavam faltando aqui.

## Theme

Arquivo: `theme.ts` (na raiz, antes `constants/theme.ts`)

```ts
colors: primary #EB0A1E, black, white, gray #999, grayLight #E5E5E5, background, textPrimary/Secondary, border #CCC
fonts: regular Afacad_400Regular, medium 500, semiBold 600, bold 700 (4 pesos, Italic removidas)
spacing: xs 4, sm 8, md 16, lg 24, xl 32, xxl 48
fontSize: xs 12, sm 14, md 16, lg 20, xl 24, xxl 32, logo 50
```

## Assets

`assets/images/`: `icon.png`, `splash-icon.png`, `android-icon-*`, `corolla-main/side/news.png`, `google-icon.png`.

Removidos (Issue #231): `react-logo.png`, `react-logo@2x.png`, `react-logo@3x.png`, `partial-react-logo.png`, `Logo_TT.svg`.
