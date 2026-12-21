<div align="center">

# ⚽ LiveRoundGoals v1.6

**Notificações de Gol na Rodada estilo TV com 7 Presets Broadcast, Transição 3D da Bola, Temas Customizáveis & Resultados da Rodada em Tempo Real para eFootball PES 2021 (Sider)**

[![Versão](https://img.shields.io/badge/vers%C3%A3o-1.6-00e676?style=for-the-badge)](https://github.com/uWaazy/LiveRoundGoals-Mod/releases)
[![PES 2021](https://img.shields.io/badge/eFootball-PES%202021%20%2F%20FL-132544?style=for-the-badge)](#compatibilidade)
[![Sider](https://img.shields.io/badge/Sider-LuaJIT%20%2B%20D3D11-f7c600?style=for-the-badge)](#instalação)
[![Temas](https://img.shields.io/badge/Temas%20%26%20Fontes-Guia-ff9f1c?style=for-the-badge)](THEMES_GUIDE.md)

**Idiomas:** 🇺🇸 [English](README.md) | 🇧🇷 **Português (Brasil)** | 🇪🇸 [Español](README.es.md)

<br/>

<img src="../Previews/preview_3d_transition.gif" alt="LiveRoundGoals v1.6 — Preview da Transição 3D da Bola" width="82%"/>

</div>

---

## ✨ Recursos

- **📺 7 Presets Visuais de Transmissão Prontos (`F4` — Troca + Preview Instantâneo em 1 Tecla):**
  - Alterne com uma única tecla (**`F4`**) entre o card padrão adaptativo e **7 visuais prontos inspirados em transmissões reais**: **Globo / SporTV Clean** *(sem fundo + Fade Suave)*, **ESPN / Libertadores**, **Premier League Flash**, **Globo / Premiere Pílula**, **Prime Video / CazéTV Glass**, **UEFA / TNT Sports Oficial** *(com Bola 3D Starball)* e **DAZN / Serie A Minimal** — cada um com seu próprio estilo procedural de **Bola 3D combinando**.
- **⚽ Transição 3D Suave "Gol da Rodada" (GPU Shader 3D):**
  - Shader 3D em tempo real na GPU com **6 estilos procedurais de bola** que revela e recolhe o card sem travamentos.
  - No tema padrão (`auto` / temas custom), alterne em tempo real via **`End`** (`Bola 3D Globo`, `Quique Elástico`, `Deslize TV`, `Zoom Suave`, `Fade Suave`).
- **🎨 Temas, Fontes & Áudio Customizáveis pelo Usuário ([Ver Guia Completo](THEMES_GUIDE.md)):**
  - Edite cores, opacidade, bordas, cantos arredondados, transição 3D, **qualquer fonte do Windows ou arquivo `.ttf`/`.otf`** no tema padrão em `modules\LiveRoundGoals\themes\<tema>\theme.ini`, e **troque o áudio/bipe da notificação de gol** por qualquer som `.wav` em `content\LiveRoundGoals\gol.wav` *(ou substituindo `modules\LiveRoundGoals\gol.wav`)*.
- **🌟 Suporte Oficial à Master Liga & Rumo ao Estrelato (Become a Legend / BAL):**
  - Funciona oficialmente tanto na **Master Liga** quanto no **Rumo ao Estrelato (BAL)**, incluindo entrada vindo do banco no 2º tempo com avanço silencioso dos placares sem spam de cards antigos.
- **📅 Filtro da Rodada Alternável (`F5`):**
  - **Mesmo Dia e Horário (Padrão):** Exibe apenas os outros jogos que acontecem no mesmo dia e janela horária da sua partida.
  - **Rodada Inteira:** Aperte **`F5`** (ou `[2]` no Sider) a qualquer momento para alternar e acompanhar todos os jogos da rodada completa.
- **🫥 Transparência Inteligente (Auto-Fade pela Bola):**
  - O placar fica transparente (`25%`) automaticamente apenas quando o jogador com a bola passa exatamente por cima do canto onde o card está aparecendo.
- **📊 Painel de Resultados da Rodada (Pausa / Intervalo / Fim de Jogo):**
  - Inicia **desativado por padrão** em uma barra compacta inferior e acompanha suavemente o slide do menu do PES 2021.
  - Navegue com **`R3` / `L3`** no controle **ou** **`]` / `[`** (`PgUp` / `PgDn`, `Numpad 7/9`) no teclado para abrir a **Grade Dupla Broadcast (2 Colunas)** 100% sincronizada com a tabela oficial.

---

## 🖼️ Previews

### 📊 Painel de Resultados da Rodada (`L3` / `R3`)
<p align="center">
  <img src="../Previews/preview_08_painel_resultados_rodada.png" alt="Painel de Resultados da Rodada (Grade 2 Colunas)" width="96%"/>
</p>

### 📺 Presets Visuais de Transmissão Prontos (Animados — Alternáveis com `F4`)
<p align="center">
  <img src="../Previews/preview_preset_sportv_clean.gif" alt="Globo / SporTV Clean (Sem Fundo + Fade Suave)" width="48%"/>
  <img src="../Previews/preview_preset_espn_broadcast.gif" alt="ESPN / Libertadores (Bola 3D ESPN)" width="48%"/>
</p>
<p align="center">
  <img src="../Previews/preview_preset_pl_goal_flash.gif" alt="Premier League Flash (Bola 3D Flight)" width="48%"/>
  <img src="../Previews/preview_preset_premiere_pill.gif" alt="Globo / Premiere Pílula (Bola 3D Premiere)" width="48%"/>
</p>
<p align="center">
  <img src="../Previews/preview_preset_prime_glass.gif" alt="Prime Video / CazéTV Glass (Bola 3D Cyber)" width="48%"/>
  <img src="../Previews/preview_preset_ucl_broadcast.gif" alt="UEFA / TNT Sports Oficial (Bola 3D UCL Starball)" width="48%"/>
</p>
<p align="center">
  <img src="../Previews/preview_preset_dazn_minimal.gif" alt="DAZN / Serie A Minimal (Bola 3D DAZN)" width="48%"/>
</p>

---

## 📦 Instalação

> ⚠️ **Aviso de Compatibilidade de Patches:** Este mod foi **criado e desenvolvido em cima do BMPES**, e recebeu **algumas correções para o SP Football Life 2027 (FL27)** *(pode funcionar ou não dependendo da build/configuração)*. Sobre **outros patches**, não temos certeza nem garantia de que funcione corretamente.

1. Baixe o arquivo **`LiveRoundGoals_v1.6.zip`** na aba [Releases](https://github.com/uWaazy/LiveRoundGoals-Mod/releases/tag/v1.6) (ou copie a pasta `modules` deste pacote).
2. Extraia/copie a pasta **`modules`** para a pasta principal do seu PES 2021 / Sider (onde fica o `sider.ini`).
3. Abra o **`sider.ini`** no Bloco de Notas e confirme que estas opções estão ativas:
   ```ini
   luajit.ext.enabled = 1
   match-stats.enabled = 1
   ```
4. Adicione esta linha na lista de módulos Lua do seu **`sider.ini`**:
   ```ini
   lua.module = "LiveRoundGoals.lua"
   ```
5. Salve o `sider.ini` e abra o jogo normalmente pelo **Sider**.

Tradução francesa revisada por [ITRecords38](https://github.com/ITRecords38). Selecione francês com F3 ou use lang=fr em config.ini. Se o calendário estiver indisponível, o mod tenta novamente no início da partida e ignora confrontos sem confirmação. Para relatar um problema, use debug_log=1, reinicie o jogo e compartilhe as linhas de layout e [SCAN] de modules/LiveRoundGoals/live_debug.log após remover caminhos pessoais.

---

## 🎮 Controles (Controle & Teclado Sem Conflito)

### Dentro do Menu de Pausa / Intervalo / Fim de Jogo
| Controle | Teclado *(livre, sem conflito)* | Ação |
| :--- | :--- | :--- |
| **`R3`** *(Clique Analógico Direito)* | **`]`** ou **`PageDown`** ou **`Numpad 9`** | Abrir Resultados da Rodada / Próxima Página |
| **`L3`** *(Clique Analógico Esquerdo)* | **`[`** ou **`PageUp`** ou **`Numpad 7`** | Página Anterior / Voltar às Estatísticas |
| **`Y` / Triângulo** ou **`SELECT`** | **`DEL`** ou **`Numpad 0`** | Esconder / Mostrar Overlay |
| **`A` / `X`** | **`Backspace`** | Fechar Painel e Voltar às Estatísticas |

### Atalhos Globais de Teclado *(funcionam a qualquer momento, sem abrir o Sider e sem conflito com LiveStatsHub)*
| Tecla | Ação |
| :--- | :--- |
| **`F4`** | Alternar Estilo / Preset Broadcast + **Preview Instantâneo** (`auto` / 7 presets TV / temas custom) |
| **`F5`** | Alternar Filtro da Rodada *(Mesmo Dia e Horário [Padrão] / Rodada Inteira)* |
| **`F3`** | Alternar Idioma (`PT-BR` / `EN` / `ES` / `FR`) |
| **`F9`** | Repetir Card de Teste do Preset Atual |
| **`DEL`** / **`SELECT + L3`** | Esconder / Mostrar Overlay na Partida ou nos Menus |
| **`End`** | Alternar Animação de Transição no Tema Padrão *(Bola 3D Globo / Quique / Deslize / Zoom / Fade)* |

### Painel do Sider (`Barra de Espaço`)
| Tecla *(com painel do Sider aberto)* | Ação |
| :--- | :--- |
| **`[1]`** / **`[2]`** | Alternar Tema Customizado / Alternar Filtro da Rodada |
| **`[3]`** | Alternar Idioma (`PT-BR` / `EN` / `ES` / `FR`) |
| **`[4]` / `[5]`** | Diminuir / Aumentar Volume do Som de Gol (`-10%` / `+10%`) |
| **`[6]`** | Alternar Filtro de Grupos *(Apenas Meu Grupo [Padrão] / Overlay + Menu / Toda a Rodada)* |
| **`[7]`** | Mudar Canto da Tela |
| **`[8]` / `[9]`** | Diminuir / Aumentar Escala (`-5%` / `+5%`) |
| **`[-]` / `[=]`** e **`PgUp` / `PgDn`** | Ajuste Fino de Posição X / Y |
| **`[0]`** | Ligar / Desligar Auto-Fade pela Bola |
| **`[B]`** / **`[T]`** | Personalizar Estilo da Bola 3D *(em qualquer overlay)* / Ligar-Desligar Sync Automático de Emissora TV *(opcional)* |
| **`[U]`** | Instalar Atualização Automática do GitHub *(quando disponível — preserva `config.ini` e temas)* |
| **`[BACKSPACE]`** | Restaurar Padrão |

---

## 🛡️ Compatibilidade e Integridade

- **Base de Desenvolvimento:**
  - ✅ **BMPES** *(patch principal onde o mod foi criado e testado)*
  - ⚠️ **SP Football Life 2027 (`FL27`)** *(recebeu correções de compatibilidade; pode funcionar ou não dependendo da versão/instalação)*
  - ❓ **Outros Patches (VirtuaRED, Dream Patch, SmokePatch, Gogosz, MARFUT, etc.):** *Não temos certeza nem garantia de funcionamento, embora o mod possua leitura dinâmica de RAM e `.cpk`.*
- Compatível com executáveis **Steam v1.07.02** e **CPY v1.1.0**, qualquer versão do Sider 7.x, teclado e controles XInput / DirectInput (DualSense/DualShock/USB).
- Renderização nativa em C++ / Direct2D / D3D11 com indexação assíncrona de `.cpk` (zero travamentos) e selo de integridade entre `LiveRoundGoals.lua` e `LiveRoundGoals.dll`. Não modifique nem renomeie o arquivo `LiveRoundGoals.lua`.

---

## 📜 Licença e Termos de Uso

**Copyright © 2026 uWaazy — Todos os Direitos Reservados.** Leia o arquivo completo em [LICENSE](../LICENSE).

> 🆓 **MOD 100% GRATUITO:** O LiveRoundGoals é totalmente grátis. **Se você pagou para alguém por este mod, você foi enganado.**

- ✅ **Permitido:** Download gratuito e uso pessoal, não comercial e offline no PES 2021 / SP Football Life.
- ❌ **Proibido sem autorização do autor (uWaazy):** Reupar/espelhar os arquivos, incluir em patches ou modpacks de terceiros *(criadores de patches interessados em integração nativa devem entrar em contato com uWaazy)*, venda/uso comercial, ou engenharia reversa/modificação de `LiveRoundGoals.dll` e `LiveRoundGoals.lua`.
- ⚠️ **Isenção de Responsabilidade:** Fornecido **"NO ESTADO EM QUE SE ENCONTRA" ("AS IS")**, sem garantias. Uso destinado exclusivamente a modos offline (Master Liga, Liga, Copa).
