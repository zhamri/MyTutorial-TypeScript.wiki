## Important to know
1. npm = node package manager
1. nvm = node version manager
1. lts = long term support

## Check all available LTS versions
```
nvm ls-remote
```

## Install & Setting node in Mac
```
# 1. Install NVM if you haven't yet
brew install nvm

# 2. Create NVM directory
mkdir ~/.nvm

# 3. Add to your shell config (zsh)
echo 'export NVM_DIR="$HOME/.nvm"' >> ~/.zshrc
echo '[ -s "$(brew --prefix nvm)/nvm.sh" ] && \. "$(brew --prefix nvm)/nvm.sh"' >> ~/.zshrc

# 4. Reload terminal config
source ~/.zshrc

# 5. Install Node.js (e.g., version 22)
nvm install 22

# 6. Set default
nvm use 22
nvm alias default 22
```

## Test
```
(base) ~ % node -v
v22.15.1
(base) ~ % npm -v
10.9.2
```