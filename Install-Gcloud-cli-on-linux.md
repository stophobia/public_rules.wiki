## Update packages and install dependencies:

```bash
sudo apt-get update
sudo apt-get install apt-transport-https ca-certificates gnupg curl
```

### Add the Google Cloud CLI software repository to your system:

```bash
echo "deb [signed-by=/usr/share/keyrings/cloud.google.gpg] https://packages.cloud.google.com/apt cloud-sdk main" | sudo tee -a /etc/apt/sources.list.d/google-cloud-sdk.list
```

### Import the Google Cloud public key:

```bash
curl https://packages.cloud.google.com/apt/doc/apt-key.gpg | sudo apt-key --keyring /usr/share/keyrings/cloud.google.gpg add -
```

> Note: The apt-key add command is deprecated. A better practice for modern systems is the method in step 2.

### Update the package list and install the CLI:

```bash
sudo apt-get update && sudo apt-get install google-cloud-cli
```