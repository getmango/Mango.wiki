### Systemd Service

You can follow the steps below to run Mango as a systemd service

1. Make sure you have the mango binary installed at `/usr/local/bin/mango`.
2. Create a file named `mango.service` at `/etc/systemd/user` with the following content

```systemd
[Unit]
Description=Mango manga server
After=network.target

[Service]
Type=simple
Restart=always
RestartSec=1
ExecStart=/usr/local/bin/mango

[Install]
WantedBy=default.target
```

3. Enable the service by running `systemctl --user enable mango.service`.
4. Now you can start Mango using `systemctl --user start mango`.