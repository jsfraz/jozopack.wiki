# Instalace na server

Prvním krokem je instalace programu k nainstalování Fabric serveru a Javy:

```bash
curl -sSL -o "/tmp/mrpack-install" "https://github.com/nothub/mrpack-install/releases/download/v0.16.9/mrpack-install-linux"
sudo install -t "/usr/local/bin" "/tmp/mrpack-install"

sudo apt install openjdk-17-jre
```

Následuje stažení a instalace serveru:

```bash
mrpack-install jozopack\ 1.0.0.mrpack --server-file fabric.jar --server-dir /home/razj/minecraft
```

Ve složce serveru (`/home/razj/minecraft`) vytvoříme soubor start.sh:

```bash
#!/bin/bash
# start server
java -Xmx4G -Xms1G -jar fabric.jar nogui
```

Spustíme `start.sh`:

```bash
sudo chmod +x start.sh
./start.sh
```

Server se spustí, vytvoří soubor `eula.txt` a zastaví se. Soubor upravíme aby hodnota `eula` odpovídala `true`:

```txt
eula=true
```

Vytvoříme soubor `/etc/systemd/system/minecraft.service` a vložíme do něj toto:

```service
[Unit]
Description=Minecraft Fabric Server
After=network.target

[Service]
WorkingDirectory=/home/razj/minecraft
ExecStart=/home/razj/minecraft/start.sh
RestartSec=30

[Install]
WantedBy=multi-user.target
```

Pomocí následujících příkazů spustíme službu:

```bash
sudo systemctl enable minecraft
sudo systemctl stop minecraft
```

Dále už stačí jen vesele dokonfigurovat zbytek a spustit server pomocí:

```bash
sudo systemctl start minecraft
```
