# Initialize

## init

```bash
sudo apt update && sudo apt upgrade
```

## chrome install

```bash
wget https://dl.google.com/linux/direct/google-chrome-stable_current_amd64.deb
```

```bash
sudo apt install -y ./google-chrome-stable_current_amd64.deb
```

```bash
rm ./google-chrome-stable_current_amd64.deb 
```

## antigravity install

```bash
sudo mkdir -p /etc/apt/keyrings
curl -fsSL https://us-central1-apt.pkg.dev/doc/repo-signing-key.gpg | \
  sudo gpg --dearmor --yes -o /etc/apt/keyrings/antigravity-repo-key.gpg
echo "deb [signed-by=/etc/apt/keyrings/antigravity-repo-key.gpg] https://us-central1-apt.pkg.dev/projects/antigravity-auto-updater-dev/ antigravity-debian main" | \
  sudo tee /etc/apt/sources.list.d/antigravity.list > /dev/null
```

```bash
sudo apt update
```

```bash
sudo apt install antigravity
```

## vscode install

```bash
sudo apt update
```

```bash
wget https://update.code.visualstudio.com/latest/linux-deb-x64/stable -O vscode.deb
```

```bash
sudo dpkg -i vscode.deb
```

```bash
rm vscode.deb
```

```bash
sudo apt update
```
```

## node, npm install

```bash
sudo apt update
```

```bash
curl -fsSL https://deb.nodesource.com/setup_lts.x | sudo -E bash -
```

```bash
sudo apt install nodejs npm -y
```

## github ssh

```bash
ls -al ~/.ssh # confirm
```

```bash
ssh-keygen -t ed25519 -C "your_email@example.com" # this also makes /.ssh
```

```bash
eval "$(ssh-agent -s)"
```

```bash
ssh-add ~/.ssh/id_ed25519
```

```bash
cat ~/.ssh/id_ed25519.pub # copy contents and paste it into github ssh
```

```bash
git config --global user.name "hypark"
```

```bash
git config --global user.email "hypark@sbigroup.co.jp"
```

## cleaning

```bash
sudo apt autoremove 
```

```bash
sudo apt clean
```

```bash
sudo rm -rf /tmp/*
```

```bash
sudo rm -rf /var/tmp/*
```

```bash
rm -rf ~/.cache/*
```

```bash
rm -rf ~/.local/share/Trash/*
```