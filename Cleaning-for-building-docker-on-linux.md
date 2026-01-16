## Cleaning

```bash
docker system prune -a --volumes -f && \
sudo apt-get clean && \
sudo apt-get autoremove -y && \
rm -rf ~/.local/share/Trash/*
```

## Confirm

```bash
df -h
```