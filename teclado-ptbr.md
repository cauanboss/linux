# Configuração de Teclado PT-BR (ABNT2)

Notas para deixar o teclado em pt-BR no CachyOS com Hyprland (Wayland).

## Contexto importante

- O Hyprland (Wayland) **ignora** o `setxkbmap` e o `/etc/default/keyboard` na
  sessão gráfica — o layout é controlado pela config do Hyprland.
- Se rodar `setxkbmap -query` e aparecer `WARNING: Running setxkbmap against an
  Xwayland server`, isso é só um aviso informativo (programas X11 emulados).
  Não é erro, mas também não configura o Wayland de verdade.

## Configurar no Hyprland (CachyOS usa config Lua)

Arquivo: `~/.config/hypr/config/inputs.lua`

No bloco `input = { ... }` adicionar:

```lua
kb_layout = "br",
kb_variant = "abnt2",
kb_model = "pc105",
kb_options = "grp:win_space_toggle",
```

- `kb_options = "grp:win_space_toggle"` → **Win+Espaço** alterna entre PT-BR e US.
- O Hyprland recarrega a config automaticamente ao salvar o arquivo (ele
  monitora mudanças).
- Verificar se aplicou: `hyprctl getoption input:kb_layout` → deve mostrar `br`.

## Observação sobre `hyprctl keyword`

Nas versões novas do Hyprland com config Lua (parser não-legado), o comando
`hyprctl keyword input:kb_layout br` NÃO funciona:

```
keyword can't work with non-legacy parsers. Use eval.
```

Use `hyprctl getoption` para consultar e `hyprctl eval` para aplicar ao vivo.
Na prática, editar o arquivo `.lua` já recarrega sozinho.

## Noctalia (barra/UI do CachyOS)

Se aparecer mensagem de migração de config legada ("Configuração legada está
sendo migrada em memória"):

1. Rodar para ver os avisos: `noctalia config validate`
2. Editar `~/.config/noctalia/config.toml` conforme os avisos
3. Revalidar: `noctalia config validate` → deve dar "✓ Config is valid"
4. Aplicar ao vivo: `noctalia msg config-reload`

Exemplos de migração já aplicados (agosto/2026):
- `widget.sysmon_*`: `show_label` → `show_value`
- `widget.temp`: `show_label` → `show_value` (show_label não existe p/ temp)
- `widget.workspaces`: `display = "none"` → `show_labels = false`

## Comandos úteis

| Comando | O que faz |
|---|---|
| `hyprctl getoption input:kb_layout` | Ver layout ativo |
| `setxkbmap -query` | Ver layout X11/Xwayland (não confiável p/ Wayland) |
| `noctalia config validate` | Validar config do noctalia |
| `noctalia msg config-reload` | Recarregar config do noctalia ao vivo |
| `localectl status` | Ver layout do sistema (console + X11) |

## Config do sistema (fallback para console/TTY)

`/etc/default/keyboard` (já configurado no CachyOS):

```
XKBMODEL="pc105"
XKBLAYOUT="br"
XKBVARIANT=""
```
