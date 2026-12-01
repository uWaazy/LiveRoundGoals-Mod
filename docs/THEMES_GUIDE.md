# 🎨 LiveRoundGoals — Guia de Temas, Fontes & Transição 3D (PT-BR / EN / ES)

Com o **LiveRoundGoals v1.4+**, qualquer jogador pode personalizar as cores, bordas, opacidade, **fontes (`.ttf` / `.otf` ou fontes do Windows)** e a **animação 3D da bola ("Gol da Rodada")** do overlay — e ainda compartilhar seus temas com a comunidade pelo GitHub!

---

## 📁 Como funciona a pasta `themes/`

Todos os temas ficam em:
```text
modules\LiveRoundGoals\themes\<nome_do_tema>\theme.ini
```

O pacote já vem com 3 temas prontos de exemplo:
- `globo_classic` — Clássico TV aberta (azul-marinho, dourado e bola 3D giratória)
- `ucl_neon` — Noites europeias (azul noturno, ciano neon, fonte `Bahnschrift` e bola 3D com quique elástico)
- `minimal_dark` — Escuro minimalista limpo

### Como ativar ou trocar de tema no jogo
- Aperte **`F4`** a qualquer momento no jogo (sem precisar abrir o Sider) para alternar entre **`auto`** (temas automáticos por competição), os **7 presets broadcast embutidos** (`sportv_clean`, `espn_broadcast`, `pl_goal_flash`, `premiere_pill`, `prime_glass`, `ucl_broadcast`, `dazn_minimal`) e todos os temas custom encontrados em `themes\` — já exibindo um preview instantâneo!
- Aperte **`[B]`** no painel do Sider (`Espaço`) para personalizar o **estilo da Bola 3D** em qualquer overlay (padrão, custom ou preset pronto), ou **`[T]`** para ligar/desligar a sincronização automática de emissora TV.
- Ou abra o overlay do Sider (`Espaço`) e aperte **`[1]`**.
- Ou defina diretamente no `modules\LiveRoundGoals\config.ini`:
  ```ini
  theme=globo_classic
  ```

---

## 🛠️ Criando seu Próprio Tema (`theme.ini`)

1. Crie uma nova pasta dentro de `modules\LiveRoundGoals\themes\`, por exemplo:
   `modules\LiveRoundGoals\themes\meu_tema\`
2. Crie um arquivo `theme.ini` dentro dela com o modelo abaixo:

```ini
[theme]
name=Meu Tema TV
author=SeuNome
description=Descricao curta do seu tema

[colors]
# Formato ARGB (8 digitos hex: AA RR GG BB) ou RGB (6 digitos hex: RR GG BB)
bg_top=F2081838
bg_bot=F6040D22
header_bg=FF0D2759
accent=FFF7C600
goal_hi=FF00E676
text_main=FFFFFFFF
text_muted=FFB8C4D8
border_color=FFF7C600

[style]
corner_radius=10
border_width=1.8
opacity=1.0

[font]
# Nome de qualquer fonte instalada no Windows (ex: Segoe UI, Bahnschrift, Impact, Arial, Oswald)
family=Segoe UI
# Opcional: arquivo .ttf ou .otf colocado dentro da propria pasta do tema (ex: MinhaFonte.ttf)
file=

[transition]
# Modos: ball3d (Gol da Rodada Globo), ball3d_bounce (Bola 3D com quique), slide (Deslize), zoom (Zoom suave)
mode=ball3d
duration=0.78
ball_primary=FFF8FAFC
ball_secondary=FF111827
ball_accent=FFF7C600
ball_spins=2.4
```

### 🔤 Usando Fontes Customizadas (`.ttf` / `.otf`)
- **Fonte já instalada no Windows:** Basta colocar o nome exato em `family=` (ex: `family=Bahnschrift` ou `family=Montserrat`) e deixar `file=` vazio.
- **Fonte própria (`.ttf` / `.otf`) sem precisar instalar no Windows:**
  1. Copie o arquivo `.ttf` ou `.otf` para dentro da pasta do seu tema (ex: `themes\meu_tema\BroadcastBold.ttf`).
  2. Coloque `file=BroadcastBold.ttf` no `theme.ini` (o `family=` é detectado automaticamente se ficar vazio ou em `Segoe UI`).
- Também é possível sobrescrever a fonte globalmente para o modo `theme=auto` editando `font_family=` e `font_file=` no `modules\LiveRoundGoals\config.ini`.

### ⚽ Personalizando a Transição 3D da Bola
- Aperte **`End`** no jogo para alternar instantaneamente entre os 4 estilos:
  - `0` / `ball3d` — **Bola 3D "Gol da Rodada" (Padrão):** bola 3D gira suavemente e abre o card do placar.
  - `1` / `ball3d_bounce` — **Bola 3D com Quique Elástico:** entra quicando com giro acelerado.
  - `2` / `slide` — **Deslize Clássico TV.**
  - `3` / `zoom` — **Zoom Suave.**
- No `theme.ini`, personalize `ball_primary` (gomos principais), `ball_secondary` (pentágonos), `ball_accent` (costura/brilho Fresnel) e `ball_spins` (voltas da bola, `0.5` a `6.0`).

### 🔊 Personalizando o Áudio / Bipe de Notificação de Gol
- Você pode trocar o som do bipe/vinheta do gol por **qualquer áudio `.wav` que quiser** (ex.: vinheta da Globo, Premiere, CazéTV, ESPN, TNT Sports, etc.):
  1. **Método Recomendado (preservado em atualizações):** coloque seu arquivo com o nome **`gol.wav`** em:
     ```text
     content\LiveRoundGoals\gol.wav
     ```
     *(Se a pasta `content\LiveRoundGoals\` não existir, basta criá-la — o mod carrega automaticamente esse arquivo com prioridade sobre o padrão!)*
  2. **Alternativa:** substitua diretamente o arquivo `modules\LiveRoundGoals\gol.wav`.
- Ajuste o volume de **`0%` (Mudo)** até **`100%`** com as teclas **`[4]`** / **`[5]`** no painel do Sider (salvo no `config.ini`).

---

## 🌐 Compartilhe seu Tema no GitHub!

Criou um tema bonito (Premiere, ESPN, CazéTV, Sky Sports, TNT Sports, Globo retrô)? Compartilhe com a comunidade:

1. **Via Pull Request (Recomendado):**
   - Faça um Fork do repositório [LiveRoundGoals-Mod](https://github.com/uWaazy/LiveRoundGoals-Mod).
   - Adicione sua pasta em `modules/LiveRoundGoals/themes/<nome_do_seu_tema>/theme.ini` *(não inclua fontes pagas/com copyright restrito — use fontes abertas como Google Fonts / OFL ou fontes do Windows)*.
   - Abra um **Pull Request** com 1 print do card de teste (`F9`).
2. **Via Issue do GitHub:**
   - Clique em **Issues → New Issue → Submit Community Theme**, cole o conteúdo do seu `theme.ini` e anexe uma captura de tela (`F9`).

---

## 🇺🇸 Quick Summary (English) / 🇪🇸 Resumen Rápido (Español)

- **EN:** Place custom themes for the default card in `modules\LiveRoundGoals\themes\<theme_name>\theme.ini`. Supports hex ARGB/RGB colors, `corner_radius`, `border_width`, `opacity`, any Windows font (`family=`) or local `.ttf`/`.otf` file (`file=`), customizable 3D ball transition (`mode=ball3d|ball3d_bounce|slide|zoom|fade`), and **custom goal notification sound** (drop any `.wav` as `content\LiveRoundGoals\gol.wav`, preserved across updates, or replace `modules\LiveRoundGoals\gol.wav`). Press **`F4`** in-game to cycle built-in TV presets & custom themes (with instant preview), **`[B]`** in Sider to customize the 3D Ball style on any overlay, **`[T]`** for optional Auto TV Broadcaster Sync, and **`End`** to cycle transition modes!
- **ES:** Coloca temas personalizados para la tarjeta estándar en `modules\LiveRoundGoals\themes\<nombre>\theme.ini`. Soporta colores ARGB/RGB, `corner_radius`, `border_width`, `opacity`, fuentes de Windows (`family=`) o archivos `.ttf`/`.otf` locales (`file=`), transición 3D del balón (`mode=ball3d|ball3d_bounce|slide|zoom|fade`) y **audio de notificación personalizado** (coloca cualquier `.wav` en `content\LiveRoundGoals\gol.wav`, conservado tras actualizaciones, o reemplaza `modules\LiveRoundGoals\gol.wav`). Pulsa **`F4`** para cambiar presets TV y temas (con vista previa instantánea), **`[B]`** en Sider para personalizar el estilo del Balón 3D en cualquier overlay, **`[T]`** para Sync Automático de Emisora TV y **`End`** para cambiar la transición!
