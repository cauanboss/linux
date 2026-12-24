# Instalações — Arch Linux (CachyOS)

Ordem recomendada para instalação do zero.

---

## ⚠️ Antes de começar: Corrigir keyring do CachyOS

Se ao rodar `pacman -Sy` aparecer o erro:
```
erro: cachyos-extra-v3: a assinatura de "CachyOS <admin@cachyos.org>" é inválida
```

Resolva com:
```bash
sudo pacman-key --refresh-keys
sudo pacman -Syy
```

Se persistir, forçar reinstalação do keyring:
```bash
sudo rm -f /var/lib/pacman/sync/cachyos-extra-v3.db*
curl -O https://mirror.cachyos.org/repo/x86_64/cachyos/cachyos-keyring-20240331-1-any.pkg.tar.zst
sudo pacman -U --overwrite='*' cachyos-keyring-20240331-1-any.pkg.tar.zst
sudo pacman -Syy
```


---

## 1. Base

| Ordem | Pacote | Comando | Pra quê |
|---|---|---|---|
|| 1.1 | **yay** (já instalado) | — | AUR helper — substitui paru |
| 1.2 | **unzip** | `sudo pacman -S unzip` | Descompactar ZIP |
| 1.3 | **openssh** | `sudo pacman -S openssh` | SSH |

## 2. Dev Core

| Ordem | Pacote | Comando | Pra quê |
|---|---|---|---|
| 2.1 | **n** | `sudo pacman -S n` | Gerenciador de versões Node.js |
| 2.2 | **kilo** | `npm i -g kilo` | Gerenciador de projetos com IA |
| 2.3 | **goenv** | `git clone https://github.com/go-nv/goenv.git ~/.goenv` | Gerenciador de versões Go (config no fish: `set -gx GOENV_ROOT "$HOME/.goenv"` + `fish_add_path "$GOENV_ROOT/bin"` + `goenv init - \| source`) |

## 3. Shell e Terminal

| Ordem | Pacote | Comando | Pra quê |
|---|---|---|---|
| 3.1 | **zsh** | `sudo pacman -S zsh` | Shell alternativo |
| 3.2 | ohmyzsh | `sh -c "$(curl -fsSL https://raw.github.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"` | Framework de config do zsh |
| 3.3 | zsh-autosuggestions | `git clone https://github.com/zsh-users/zsh-autosuggestions ~/.oh-my-zsh/custom/plugins/zsh-autosuggestions` | Sugestões de comandos |
| 3.4 | zsh-syntax-highlighting | `git clone https://github.com/zsh-users/zsh-syntax-highlighting ~/.oh-my-zsh/custom/plugins/zsh-syntax-highlighting` | Highlight de sintaxe |
| 3.5 | **kitty** | `sudo pacman -S kitty` | Terminal GPU (padrão no Hyprland). SSH: usar `kitten ssh` (não `ssh` puro) |

## 4. Ferramentas Dev

| Ordem | Pacote | Comando | Pra quê |
|---|---|---|---|
| 4.1 | **docker** | `sudo pacman -S docker` | Containers |
| 4.2 | **ripgrep** | `sudo pacman -S ripgrep` | Busca rápida em código |
| 4.3 | **rtk** | `npm i -g rtk` | Release tool (semver/changelog/git tag) — `rtk release`. ATENÇÃO: é o cliffano/rtk; NÃO é o rtk-ai/rtk (token killer) |
| 4.4 | **micro** | `sudo pacman -S micro` | Editor de texto no terminal |
| 4.5 | **meld** | `sudo pacman -S meld` | Diff/merge visual |
| 4.6 | **btop** | `sudo pacman -S btop` | Monitor de sistema no terminal |
| 4.7 | **fastfetch** | `sudo pacman -S fastfetch` | Info do sistema |
| 4.8 | **9router** | `npm install 9router` (⚠️ ainda NÃO instalado) | Gateway de IA (CLI/proxy/API) — pacote npm, v0.5.55 |
| 4.9 | **JetBrains Toolbox** | manual (abaixo) | Gerenciador das IDEs JetBrains (DataGrip, IntelliJ, etc.) — instalado 18/ago/2026, v3.6.4.86641 |

### 4.9 — JetBrains Toolbox (instalação manual)

**Instalado em:** 18/ago/2026 — v3.6.4.86641 (tar.gz baixado do site oficial)

**Passo 1:** Extrair o tar.gz baixado:
```bash
tar -xzf ~/Downloads/jetbrains-toolbox-*.tar.gz
```

**Passo 2:** Mover para o local do usuário (instalação user-local, sem sudo):
```bash
mkdir -p ~/.local/share/JetBrains
mv ~/Downloads/jetbrains-toolbox-3.6.4.86641 ~/.local/share/JetBrains/Toolbox
```

**Passo 3:** Executar o binário uma vez — ele se auto-instala (registra os .desktop no launcher):
```bash
~/.local/share/JetBrains/Toolbox/bin/jetbrains-toolbox
```

**Passo 4:** Symlink para o comando funcionar no shell:
```bash
ln -sf ~/.local/share/JetBrains/Toolbox/bin/jetbrains-toolbox ~/.local/bin/jetbrains-toolbox
```

**Resultado:**
- Atalhos registrados em `~/.local/share/applications/` (jetbrains-toolbox.desktop + jetbrainsd.desktop)
- Launcher do Hyprland já encontra o Toolbox
- Comando `jetbrains-toolbox` disponível no PATH (via ~/.local/bin)

**Para atualizar:** O próprio Toolbox se atualiza sozinho (notifica e aplica novas versões). Não precisa reinstalar manualmente.

**⚠️ Se quiser instalação gerenciada pelo pacman em vez de manual:** `paru -S jetbrains-toolbox` (AUR).

---

## 5. Navegadores e Editor

| Ordem | Pacote | Comando | Pra quê |
|---|---|---|---|
| 5.1 | **firefox** | `sudo pacman -S firefox` | Navegador |
|| 5.2 | **brave** | `yay -S brave-bin` | Navegador alternativo |
| 5.3 | cursor | AppImage / site | Editor com IA |

## 6. Cloud e Sincronização

| Ordem | Pacote | Comando | Pra quê |
|---|---|---|---|
| 6.1 | **rclone** | `sudo pacman -S rclone` | Sync de cloud |
|| 6.2 | **rclone-ui-bin** | `yay -S rclone-ui-bin` | Interface gráfica pro rclone |
| 6.3 | ssh-agent | systemd user socket (ver abaixo) | Agente SSH sempre ativo via socket activation |

## 7. Bancos de Dados

| Ordem | Pacote | Comando | Pra quê |
|---|---|---|---|
| 7.1 | **datagrip** | JetBrains Toolbox (item 4.9) | IDE de banco de dados |

## 8. Gaming

| Ordem | Pacote | Comando | Pra quê |
|---|---|---|---|
| 8.1 | **steam** | `sudo pacman -S steam` | Plataforma de jogos |
| 8.2 | **gamemode** | `sudo pacman -S gamemode` | Otimização de CPU/GPU em jogos |

## 9. Utilitários

| Ordem | Pacote | Comando | Pra quê |
|---|---|---|---|
| 9.1 | **wl-clipboard** | `sudo pacman -S wl-clipboard` | Clipboard Wayland |
| 9.2 | **dolphin** | `sudo pacman -S dolphin` | Gerenciador de arquivos |
| 9.3 | **shelly** | `sudo pacman -S shelly` | Gerenciador gráfico de pacotes |
| 9.4 | **gear-lever** | flatpak | Gerenciador de AppImages |
| 9.5 | **warehouse** | flatpak | Gerenciador de Flatpaks |
| 9.6 | **mission center** | flatpak | Monitor de sistema gráfico |
| 9.7 | **flatsweep** | flatpak | Limpeza de resíduos Flatpak |
| 9.8 | **ente auth** | flatpak | Autenticador 2FA |
| 9.9 | **localsend** | flatpak | Compartilhamento de arquivos local |
| 9.10 | **transmission** | `sudo pacman -S transmission` | Cliente BitTorrent |
| 9.11 | **linux toys** | `curl -fsSL linux.toys/install.sh \| sh` | Utilitários Linux |
| 9.12 | **zapzap** | flatpak (`flatpak install flathub com.rtosta.zapzap`) | WhatsApp para Linux — cliente não-oficial |

## 10. Segurança e Sistema

| Ordem | Pacote | Comando | Pra quê |
|---|---|---|---|
| 10.1 | **gufw** | `sudo pacman -S gufw` | Firewall gráfico |
| 10.2 | **clamav** | `sudo pacman -S clamav` | Antivírus |
| 10.3 | **hypridle** | `sudo pacman -S hypridle` | Gerenciador de inatividade |

## 11. Aparência

| Ordem | Pacote | Comando | Pra quê |
|---|---|---|---|
|| 11.1 | **sddm-astronaut-theme** | `yay -S sddm-astronaut-theme` | Tema de login SDDM |

---

## 12. Ajustes Pós-Instalação

Depois de tudo instalado, aplicar estas configurações:

| Ordem | Ajuste | O que faz |
|---|---|---|
| 12.1 | **Monitor principal + 155Hz + VRR** | Configurar monitor externo como principal, resolução/refresh nativa, e FreeSync |
| 12.2 | Hypridle config | `hypridle.conf` — timeout 5min lock, 10min dpms-off |
| 12.3 | Noctalia corner migration | `config.toml` — `corner = { ... }` em vez de `radius_*` |
| 12.4 | Noctalia mapeado | Launcher (`SUPER+Space`), lock (`SUPER+L`), notifs (`SUPER+A`), screenshots (`Print`) |
| 12.5 | Kitty SSH | Usar `kitten ssh` em vez de `ssh` puro |

### 12.1 — Monitor Principal + 155Hz + VRR

**Problema:** O monitor externo não era reconhecido como principal (workspaces abriam no laptop), estava a 60Hz mesmo com painel 155Hz, e FreeSync não funcionava.

**Solução:** Requer 3 arquivos de config do Hyprland (CachyOS):

#### Passo 1: Descobrir nome da saída do monitor
```bash
hyprctl monitors | grep Monitor
# Exemplo de saída:
# Monitor HDMI-A-1 (ID ...):  
# Monitor eDP-1 (ID ...):
```

#### Passo 2: Configurar `~/.config/hypr/config/variables.lua`
```lua
-- Monitors
MONITOR1 = "HDMI-A-1"   -- monitor externo (ou DP-1, dependendo do cabo)
MONITOR2 = "eDP-1"       -- tela do notebook
MONITOR3 = ""
PRIMARY_MONITOR = MONITOR1  -- força externo como principal
```

#### Passo 3: Configurar `~/.config/hypr/config/monitors.lua`
```lua
hl.monitor({
    output    = MONITOR1,
    mode      = "preferred",   -- usa resolução/refresh nativa do monitor (ex: 2560x1440@155)
    position  = "0x0",         -- primário na esquerda
    scale     = "1",
})

hl.monitor({
    output    = MONITOR2,
    mode      = "preferred",
    position  = "1920x0",      -- secundário à direita do primário
    scale     = "1.5",
    mirror    = "HDMI-A-1",    -- espelha o externo (opcional: remova para estender)
})
```

#### Passo 4: Ativar VRR/FreeSync em `~/.config/hypr/config/misc.lua`
```lua
hl.config({
    misc = {
        vrr = 3,   -- 0=desligado, 1=apenas fullscreen, 2=sempre que possível, 3=sempre forçado (gaming)
        ...
    },
})
```

#### Passo 5: Aplicar sem reiniciar
```bash
hyprctl reload
```

### 12.6 — SSH Agent sempre ativo (socket activation)

**Problema:** O `ssh-agent` não ficava ativo entre sessões; `SSH_AUTH_SOCK` vazio no fish.

**Solução:** Usar o serviço systemd user que já vem no Arch/CachyOS, com socket activation (o agente sobe sob demanda e fica disponível para qualquer terminal).

**Passo 1:** Habilitar o socket (faz o agente iniciar junto com a sessão):
```bash
systemctl --user enable --now ssh-agent.socket
```

**Passo 2:** Apontar o fish para o socket do systemd — adicionar ao `~/.config/fish/config.fish`:
```fish
set -gx SSH_AUTH_SOCK "$XDG_RUNTIME_DIR/ssh-agent.socket"
```

**Verificar:**
```bash
export SSH_AUTH_SOCK="$XDG_RUNTIME_DIR/ssh-agent.socket"
ssh-add -l        # deve responder (The agent has no identities / listar chaves)
systemctl --user status ssh-agent   # deve estar active (running)
```

**Observação:** O serviço fica `inactive (dead)` até o primeiro uso — é o comportamento normal do socket activation (o socket fica `listening` e sobe o agente sob demanda). Não é erro.

**Adicionar chaves (uma vez):**
```bash
ssh-add ~/.ssh/id_ed25519
```

## 13. Áudio

| Ordem | Pacote | Comando | Pra quê |
|---|---|---|---|
| 13.1 | **easyeffects** | `sudo pacman -S easyeffects` | Equalizador de sistema — EQ paramétrico, Bass Boost, compressor, reverb, surround |
| 13.2 | **calf** (Calf Studio Gear) | `sudo pacman -S calf` | Plugins LV2 usados pelo EasyEffects (Bass Enhancer, Stereo Tools, Reverb) — REQUERIDO para presets Dolby Atmos etc. |
| 13.3 | **pipewire** | já incluso no CachyOS | Servidor de áudio (substitui PulseAudio/JACK) |
| 13.4 | **pipewire-pulse** | já incluso | Compatibilidade com apps PulseAudio |

### Configuração Rápida

1. Abrir EasyEffects → aba **Output**
2. Clicar **Add Effect** → **Equalizer**
3. Escolher preset (ex: "Loudness", "Rock", "Electronic", "Bass Boost")
4. Ou ajustar bandas manualmente clicando no gráfico

O equalizador aplica automaticamente sobre **toda** saída de áudio (Spotify, navegador, player de música, etc).

### 13.4 — Presets da comunidade (JackHack96)

**Repositório clonado em:** `~/Projetos/easyeffects-presets/` (JackHack96/EasyEffects-Presets)

**⚠️ Local correto dos presets (EasyEffects moderno usa XDG data dir):**
```
~/.local/share/easyeffects/output/   ← presets .json
~/.local/share/easyeffects/irs/      ← impulsos de convolução .irs
```
NÃO usar `~/.config/easyeffects/` para presets — é só config do app (o que for copiado lá vai parar na lixeira).

**O que foi instalado (ago/2026):**
- 9 presets em `output/`: Perfect EQ, Boosted, Bass Boosted, Bass Enhancing + Perfect EQ (+ Low Latency), Advanced Auto Gain, Dolby Atmos, Loudness+Autogain, Speaker Sync
- 25 arquivos IRS em `irs/` (Razor Surround, Dolby ATMOS, MaxxAudio, Waves, etc.)

**⚠️ Dependência: Calf Studio Gear**
Vários efeitos do EasyEffects (Bass Enhancer, Stereo Tools, Reverb) são na verdade plugins LV2 do Calf Studio Gear. Sem ele, o EasyEffects avisa:
```
Amplificador dos Graves não pode ser usado porque Calf Studio Gear não está instalado no sistema.
```
Instalar: `sudo pacman -S calf` → depois **reiniciar o EasyEffects** para detectar os plugins (ele escaneia `/usr/lib/lv2/`).

**Melhor preset para filmes:** **Dolby Atmos** (palco sonoro amplo/imersivo). Para ação/sci-fi: **Bass Enhancing + Perfect EQ** (graves + surround). Uso geral: **Perfect EQ** (neutro).

### 13.5 — Presets próprios por uso (Filmes / Músicas / Jogos)

⚠️ O usuário prefere som NEUTRO — rejeitou os presets "coloridos" da comunidade (Dolby Atmos soa como "eco de caverna" em filmes). Por isso foram criados presets próprios discretos, baseados em templates do projeto hermes-brain (`~/Projetos/hermes-brain/skills/media/easyeffects/templates/`).

Instalados em `~/.local/share/easyeffects/output/` com nomes pt-BR:

| Preset | Cadeia | Curva principal |
|---|---|---|
| **Filmes** | EQ → Compressor (Upward) → Limitador | hi-pass 30, 60 +1.5, 120 +1.0, 300 -1.5, 1k 0, **2.5k +2.5 (diálogo)**, 6k +1.0, 12k +1.0 |
| **Musicas** | EQ → Limitador | 60 +1.5, 120 +1.0, 300 -1.0, 1k 0, 3k +1.5, 8k +2.0, 14k +1.5, hi-pass 30 (V suave) |
| **Jogos** | EQ → Compressor (Upward suave) → Limitador | hi-pass 30, 60 +1.0, 120 +0.5, 300 -0.5, 1k 0, **2.5k +2.0 (passos)**, 6k +1.5, 12k +1.0 |

Origem: templates do hermes-brain (`musicas.json` e `jogos.json` criados em ago/2026; `filmes.json` já existia). Atualizar na skill easyeffects do hermes-brain se mudar as curvas.

**Para atualizar presets depois:**
```bash
cd ~/Projetos/easyeffects-presets && git pull
cp *.json ~/.local/share/easyeffects/output/
cp irs/*.irs ~/.local/share/easyeffects/irs/
```

---

## 14. Auditoria do ambiente atual

**Verificado em 24/dez/2026** no CachyOS. Esta seção registra o estado observado, sem instalar ou remover pacotes.

### Confirmados instalados

| Categoria | Itens confirmados |
|---|---|
| Base e ferramentas | `yay`, `unzip`, `kitty`, `docker`, `docker-compose`, `ripgrep`, `micro`, `meld`, `btop`, `fastfetch` |
| Navegadores e apps | Brave (`brave-bin`), Firefox (Flatpak), JetBrains Toolbox (local), DataGrip (comando via Toolbox) |
| Jogos | Steam, GameMode (`gamemoderun`) |
| Utilitários e sistema | `wl-clipboard`, Dolphin, Shelly, GUFW, `hypridle` |
| Áudio | EasyEffects, Calf |
| Flatpaks observados | LM Studio, Discord, ZapZap, Transmission, Beekeeper Studio, apps Storyteller (ArtCraft Launcher, DeckCraft, GridCraft, PDFCraft, SoundCraft e WordCraft), ZSNES |

### Não encontrados na verificação

Os comandos abaixo não foram encontrados no PATH; os pacotes correspondentes também não apareceram na lista de pacotes explicitamente instalados quando aplicável. Isso não exclui instalações locais fora do PATH.

| Item | Evidência / observação |
|---|---|
| `openssh` | pacote não consta na lista explícita; `ssh` não encontrado no PATH |
| `n`, `kilo`, `goenv` | comandos não encontrados |
| `rtk` | não consta entre os pacotes npm globais nem no PATH |
| `rclone` | comando não encontrado |
| ClamAV | pacote `clamav` não consta na lista explícita nem comando `clamav` no PATH; `clamui` está instalado |

### Observações

- `pacman -Qqe` representa pacotes explicitamente instalados, não o inventário completo de dependências.
- Flatpak listou `io.beekeeperstudio.desktop` duas vezes (ambas como instalação system/master); confirmar a duplicidade antes de contar ou remover.
- A seção reflete uma auditoria pontual; revisar após instalações ou remoções.

