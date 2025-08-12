# install

install neovim 

```
curl -LO https://github.com/neovim/neovim/releases/latest/download/nvim-linux-x86_64.tar.gz
sudo rm -rf /opt/nvim
sudo tar -C /opt -xzf nvim-linux-x86_64.tar.gz
export PATH="$PATH:/opt/nvim-linux-x86_64/bin"

```

install [Nerd Font](https://www.nerdfonts.com/)

```
sudo mkdir -p /usr/local/share/fonts
sudo cp fonts/*.ttf /usr/local/share/fonts/
sudo fc-cache -fv
fc-list
```

```
# required
mv ~/.config/nvim{,.bak}

# optional but recommended
mv ~/.local/share/nvim{,.bak}
mv ~/.local/state/nvim{,.bak}
mv ~/.cache/nvim{,.bak}
```

```
git clone https://github.com/ArvinShaffer/starter.git ~/.config/nvim

```


A starter template for [LazyVim](https://github.com/LazyVim/LazyVim).
Refer to the [documentation](https://lazyvim.github.io/installation) to get started.
