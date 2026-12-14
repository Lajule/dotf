# dotf

## install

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
