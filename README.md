# dotf

| Tool | GitHub Repository | Description |
|---|---|---|
| `gum` | [charmbracelet/gum](https://github.com/charmbracelet/gum) | A tool for creating glamorous, interactive shell scripts with prompts, menus, and styled output. |
| `bat` | [sharkdp/bat](https://github.com/sharkdp/bat) | A modern replacement for `cat` with syntax highlighting, line numbers, and Git integration. |
| `fzf` | [junegunn/fzf](https://github.com/junegunn/fzf) | A general-purpose command-line fuzzy finder for quickly searching files, history, and other lists. |
| `eza` | [eza-community/eza](https://github.com/eza-community/eza) | A modern replacement for `ls` with colors, icons, Git integration, and tree views. |
| `zoxide` | [ajeetdsouza/zoxide](https://github.com/ajeetdsouza/zoxide) | A smarter `cd` command that learns your most frequently visited directories. |
| `ripgrep` | [BurntSushi/ripgrep](https://github.com/BurntSushi/ripgrep) | An extremely fast recursive search tool that respects `.gitignore` rules. |
| `fd` | [sharkdp/fd](https://github.com/sharkdp/fd) | A simple, fast, and user-friendly alternative to the traditional `find` command. |
| `try` | [hidden-salmon/awesome-cli](https://github.com/hidden-salmon/awesome-cli) | A command-line utility for experimenting with commands in an isolated environment. |
| `fastfetch` | [fastfetch-cli/fastfetch](https://github.com/fastfetch-cli/fastfetch) | A fast system information tool that displays OS, hardware, and software details in the terminal. |
| `lazygit` | [jesseduffield/lazygit](https://github.com/jesseduffield/lazygit) | A simple terminal UI for managing Git repositories, commits, branches, and staging. |
| `lazydocker` | [jesseduffield/lazydocker](https://github.com/jesseduffield/lazydocker) | A terminal UI for managing Docker containers, images, volumes, and services. |
| `btop` | [aristocratos/btop](https://github.com/aristocratos/btop) | A resource monitor that provides a real-time overview of CPU, memory, disks, network, and processes. |
| `cliamp` | [bjarneo/cliamp](https://github.com/bjarneo/cliamp) | A retro-inspired terminal music player, featuring playlists, streaming, and audio visualization. |
| `mise` | [jdx/mise](https://github.com/jdx/mise) | A development environment manager for installing and managing language runtimes and CLI tools. |
| `starship` | [starship/starship](https://github.com/starship/starship) | A minimal, fast, and customizable cross-shell prompt. |

## Install

### apt

```sh
# https://github.com/charmbracelet/gum#installation
sudo mkdir -p /etc/apt/keyrings
curl -fsSL https://repo.charm.sh/apt/gpg.key | sudo gpg --dearmor -o /etc/apt/keyrings/charm.gpg
echo "deb [signed-by=/etc/apt/keyrings/charm.gpg] https://repo.charm.sh/apt/ * *" | sudo tee /etc/apt/sources.list.d/charm.list

# https://mise.jdx.dev/installing-mise.html#apt
sudo add-apt-repository -y ppa:jdxcode/mise

sudo apt update && sudo apt install -y gum bat fzf eza zoxide ripgrep fd-find try fastfetch lazygit lazydocker btop cliamp mise starship

mkdir -p ~/.local/bin

# https://github.com/sharkdp/bat#on-ubuntu-using-apt
ln -s /usr/bin/batcat ~/.local/bin/bat

# https://github.com/sharkdp/fd#on-ubuntu
ln -s $(which fdfind) ~/.local/bin/fd
```

### pacman

```sh
sudo pacman -S gum bat fzf eza zoxide ripgrep fd fastfetch lazygit lazydocker btop mise starship
yay -S try cliamp
```

### brew

```sh
brew update
brew install gum bat fzf eza zoxide ripgrep fd try fastfetch lazygit lazydocker btop mise starship
brew install bjarneo/cliamp/cliamp
```
