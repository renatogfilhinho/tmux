### TMUX – Cheat Sheet Técnico (Versão Densa)

| SEÇÕES | Comandos |
|--------|----------|
| **SESSÕES** | `tmux new -s nome`<br>`tmux ls`<br>`tmux attach -t nome`<br>`Ctrl+b d`<br>`tmux kill-session -t nome` |
| **JANELAS** | `Ctrl+b c`<br>`Ctrl+b n / p`<br>`Ctrl+b [0-9]`<br>`Ctrl+b w`<br>`Ctrl+b ,`<br>`Ctrl+b &` |
| **PAINÉIS** | `Ctrl+b %`<br>`Ctrl+b "`<br>`Ctrl+b o`<br>`Ctrl+b ← ↑ → ↓`<br>`Ctrl+b z`<br>`Ctrl+b x`<br>`Ctrl+b q` |
| **LAYOUT / SIZE** | `Ctrl+b Ctrl+← ↑ → ↓`<br>`Ctrl+b space` |
| **COPY MODE** | `Ctrl+b [`<br>`q`<br>`Enter`<br>`Ctrl+b ]` |
| **CONFIG** | `~/.tmux.conf`<br>`Ctrl+b :source-file ~/.tmux.conf`<br>`Ctrl+b :set -g mouse on`<br>`Ctrl+b :setw -g mode-keys vi` |
