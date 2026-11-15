# Aplicativo Mobile - Componentes UI

> Atualizado em 2026-11-15 a partir da leitura de `apps/mobile/components/`. A fonte de tokens é `apps/mobile/theme.ts`.
> Componentes `Screen`, `Card`, `Badge`, `Skeleton` e `TextField` **não existem** no código — as telas montam layout com `View`/`ScrollView` locais e `StyleSheet`.

## Componentes base

### Button
- Variantes: `primary` (default), `outline`, `ghost`.
- Props: `title`, `variant`, `icon`, `style`, `textStyle`, `onPress`, `disabled`.
- Altura reduzida em telas com largura ≤ 390 (`isCompactScreen`).
- Feedback de press via `Animated` (`pressProgress`).
- Arquivo: `components/ui/Button.tsx`

### TextInput
- `TextInput` nativo com borda preta, `borderRadius: 2` e `placeholderTextColor` em `colors.gray`.
- Props: todos os `TextInputProps` + `containerStyle`.
- Arquivo: `components/ui/TextInput.tsx`

### ScreenSectionHeader
- Título (`fonts.semiBold`) + subtítulo (`fonts.medium`).
- Props: `title`, `subtitle`, `style`.
- Arquivo: `components/ui/ScreenSectionHeader.tsx`

### SocialButton
- Botão quadrado com imagem; default `size = 32`.
- Props: `icon` (`ImageSourcePropType`), `style`, `size`, `onPress` (desabilitado quando ausente).
- Arquivo: `components/ui/SocialButton.tsx`

### InteractivePressable
- `Pressable` com escala animada no press (Reanimated `withSpring`, 0.97).
- Props: todas as de `Pressable`.
- Arquivo: `components/ui/InteractivePressable.tsx`

### VehicleFallback
- Placeholder textual do veículo quando a imagem não carrega.
- Props: `model`, `version`, `color`, `chassi`, `variant` (`hero` | `card`).
- Arquivo: `components/ui/VehicleFallback.tsx`

### Logo
- Texto "ToyotaTech" ("Toyota" em `colors.primary`, "Tech" em preto, `fonts.semiBold`).
- Prop `size` (default `fontSize.logo` = 50).
- Arquivo: `components/Logo.tsx`

## Tokens (`theme.ts`)

`theme.ts` exporta **apenas quatro** objetos:

```ts
colors: primary #EB0A1E, black, white, gray #999999, grayLight #E5E5E5,
        background #FFFFFF, textPrimary #000000, textSecondary #666666, border #CCCCCC
fonts: regular Afacad_400Regular, medium 500, semiBold 600, bold 700
spacing: xs 4, sm 8, md 16, lg 24, xl 32, xxl 48
fontSize: xs 12, sm 14, md 16, lg 20, xl 24, xxl 32, logo 50
```

Não há exports de `radii`, `borders`, `touch`, `sizes`, `elevation`, `layout`, `semantic` ou `textStyles`. Sombras, raios e larguras de leitura são declarados por `StyleSheet` em cada tela.

## Padrão de página

- Telas usam `View` raiz com `flex: 1` e `backgroundColor: colors.background`.
- Conteúdo rolável: `ScrollView` com `contentContainerStyle` próprio por tela.
- Distância entre seções e paddings vêm de `spacing`.
- Formulários alinham campos com `spacing.md`/`spacing.sm` definidos localmente.
