## Preparing
```
sudo apt update && sudo apt upgrade -y
```

## Download Latest deb
```
wget 'https://code.visualstudio.com/sha/download?build=stable&os=linux-deb-x64' -O /tmp/code_latest_amd64.deb
```

## Install deb
```
sudo dpkg -i /tmp/code_latest_amd64.deb
```

## Clean
```
sudo apt autoremove && sudo apt clean
```