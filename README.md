# Nugget Minecraft Host APT

A signed package feed for the headless Nugget web panel on 64-bit Raspberry Pi OS
and Debian with Python 3.11 or newer.

```bash
sudo install -d -m 0755 /etc/apt/keyrings
sudo curl -fsSL https://sirnugget11.github.io/nugget-apt/nugget-archive-keyring.gpg -o /etc/apt/keyrings/nugget.gpg
sudo chmod 0644 /etc/apt/keyrings/nugget.gpg
printf '%s\n' 'deb [signed-by=/etc/apt/keyrings/nugget.gpg] https://sirnugget11.github.io/nugget-apt/ ./' | sudo tee /etc/apt/sources.list.d/nugget.list
sudo apt update
sudo apt install nugget
```

Run `nugget install` as your regular user for a new installation. Enter the admin
username and password in the terminal when prompted. For a running ZIP install,
use `nugget migrate` as the account that owns the Nugget service. It moves the
service to the packaged code using the existing service options. Use
`nugget reset-account` only if you need to create or change your credentials.

Update with `sudo apt update && sudo apt install --only-upgrade nugget`. The package
restarts the web panel automatically if it is running from the APT installation.
