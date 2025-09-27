# Install

## Linmux
```shell
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

Next steps:

- Run these commands in your terminal to add Homebrew to your PATH:
```shel
    echo >> /home/t33n/.zshrc
    echo 'eval "$(/home/linuxbrew/.linuxbrew/bin/brew shellenv)"' >> /home/t33n/.zshrc
    eval "$(/home/linuxbrew/.linuxbrew/bin/brew shellenv)"
```

- Install Homebrew's dependencies if you have sudo access:
```shel
    sudo apt-get install build-essential
```
