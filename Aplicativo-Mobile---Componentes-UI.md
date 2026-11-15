# Aplicativo Mobile - Componentes UI

> Atualizado em 2026-11-11 (Issue #314 - Design System). A fonte de tokens e `apps/mobile/theme.ts`.

## Componentes base

### Screen
- Container padrão de todas as telas.
- Props: `scroll` (default `true`), `keyboardAvoiding`, `edges`, `header`, `footer`, `contentStyle`.
- Aplica `layout.screenPadding` (27) nas laterais, `spacing.sm` no topo, `maxWidth: layout.readingWidth` (640) centralizado e fundo `colors.background`.
- Arquivo: `components/ui/Screen.tsx`
- Usado em: `(tabs)/home`, `(tabs)/financing`, `(tabs)/profile`, `(tabs)/vehicle-management`, `tracking`, `profile-setup`, `(auth)/_layout`.

### Button
- Variantes: `primary` (vermelho), `secondary` (preto), `outline` (borda preta, sem camada de sombra).
- Layouts: `cta` (bloco) e `row` (linha, altura `sizes.buttonRow` = 40).
- Props: `title`, `icon`, `loading`, `disabled`, `onPress`, `style`, `textStyle`, `accessibilityLabel`.
- Elevação por camada sólida deslocada em `elevation.offset` (6).
- Raio de canto `radii.button` (1px).
- Em `row`, a área de toque é garantida por `hitSlop` até `touch.minTarget` (44).
- Arquivo: `components/ui/Button.tsx`

### TextField
- Rótulo + `TextInput` + mensagem de erro.
- Props: `label`, `error`, `containerStyle` e todos os `TextInputProps`.
- Arquivo: `components/ui/TextField.tsx`

### TextInput
- Campo com borda preta (`borders.thin`) e raio `radii.sm` (1px).
- `containerStyle` aceita `StyleProp<ViewStyle>`.
- Arquivo: `components/ui/TextInput.tsx`

### Card
- Fundo branco, borda `borders.thin` e raio `radii.sm` (1px).
- Props: `padding` (default `spacing.md`), `style`.
- Arquivo: `components/ui/Card.tsx`

### Badge
- Chip com raio `radii.sm` e texto `textStyles.badge`; aceita `style` e `textStyle`.
- Props: `label`, `style`.
- Arquivo: `components/ui/Badge.tsx`

### Skeleton
- Bloco de carregamento com dimensão fixa e pulso de opacidade (`Animated` nativo, `useNativeDriver`).
- Props: `height` (obrigatória), `width` (default `"100%"`), `borderRadius`, `accessibilityLabel`, `style`.
- Com `accessibilityLabel` vira `progressbar`; sem rótulo fica oculto do leitor de tela.
- Arquivo: `components/ui/Skeleton.tsx`

### SocialButton
- Quadrado 60x60, borda preta.
- Recebe `source` imagem (ex: `google-icon.png`).
- Arquivo: `components/ui/SocialButton.tsx`

### ScreenSectionHeader
- Título (Afacad_600SemiBold) + subtítulo (Afacad_500Medium).
- Arquivo: `components/ui/ScreenSectionHeader.tsx`

### InteractivePressable
- `Pressable` com feedback de escala no press.
- Arquivo: `components/ui/InteractivePressable.tsx`

### VehicleFallback
- Imagem de fallback quando a foto do veículo não carrega.
- Arquivo: `components/ui/VehicleFallback.tsx`

### Logo
- Texto "ToyotaTech" ("Toyota" vermelho #EB0A1E, "Tech" preto).
- Prop `size` controla o tamanho.
- Arquivo: `components/Logo.tsx`

## Tokens (`theme.ts`)

```ts
colors: primary #EB0A1E, black, white, gray #999, grayLight #E5E5E5, background, textPrimary/Secondary, border #CCC
fonts: regular Afacad_400Regular, medium 500, semiBold 600, bold 700
fontSize: xs 12, sm 14, md 16, lg 20, xl 24, xxl 32, logo 50
spacing: xs 4, sm 8, md 16, lg 24, xl 32, xxl 48
radii: button 1, sm 1, md 6, lg 12
borders: thin 1, strong 2, color preto
touch: minTarget 44
sizes: buttonRow 40, inputField 50
elevation: offset 6
layout: screenPadding 27, authPadding 55, sectionGap 40, formGap 16, readingWidth 640
semantic: error (#EB0A1E), surface (branco), outline (preto), textMuted (#666)
textStyles: label, caption, badge
```

## Padrão de página

- Margem lateral: `layout.screenPadding` (27).
- Topo: `spacing.sm`; listas longas usam `paddingBottom` de `spacing.xxl * 2`.
- Distância entre seções: `layout.sectionGap` (40).
- Formulários: `gap` de `layout.formGap` (16).
- Largura de leitura: `layout.readingWidth` (640), centralizada.
- Telas com cabeçalho ou rodapé fixo usam as props `header`/`footer` do `Screen`, nunca um `ScrollView` externo.

## Mapa de skeletons por tipo de tela

| Tipo de tela | Blocos | Dimensão fixa |
| --- | --- | --- |
| Dashboard/Home | hero + botão + cards horizontais | 300 / `sizes.buttonRow` / 180x180 |
| Lista/Tracking | card do veículo + linhas | 300 / 70 por passo, 40 por linha de documento |
| Formulário/Perfil | um bloco por campo | `sizes.inputField` (50) |
| Detalhe/Financiamento | um bloco por card | `minHeight` do card real (160, 142) |

Regras: dimensão sempre igual ao conteúdo final; skeleton só no carregamento inicial (nunca durante o salvamento); um `accessibilityLabel` por seção.
