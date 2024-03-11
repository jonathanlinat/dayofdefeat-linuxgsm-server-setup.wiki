In this guide, we'll walk you through the steps to launch your own Day of Defeat server using LinuxGSM on a Linux-based Virtual Private Server (VPS).

By following this guide, you'll learn how to establish a secure connection to your VPS, update your system packages, prepare for LinuxGSM installation, and configure your server for optimal performance.

Whether you're setting up a server for friends or a wider community, these instructions will ensure a smooth setup process and a stable gaming environment.

## Installation

### Establishing a Secure Connection

To securely connect to your VPS, use SSH by replacing `<ip-address>` with your server's actual IP:

```bash
ssh root@<ip-address> -p 22
```

### Updating System Packages

Keep your system packages current with the following commands:

```bash
sudo apt update && sudo apt dist-upgrade --auto-remove --purge -y
```

### Preparing for LinuxGSM

Before installing LinuxGSM, you'll need to install its dependencies:

```bash
sudo dpkg --add-architecture i386 && sudo apt update && sudo apt install -y curl wget file tar bzip2 gzip unzip bsdmainutils python3 util-linux ca-certificates binutils bc jq tmux netcat lib32gcc-s1 lib32stdc++6 libsdl2-2.0-0:i386 steamcmd
```

### Creating a Secure User Environment

For enhanced security, set up a non-root user:

```bash
adduser dodserver && su - dodserver
```

### Acquiring LinuxGSM

Download and set up LinuxGSM for Day of Defeat:

```bash
curl -Lo linuxgsm.sh https://linuxgsm.sh && chmod +x linuxgsm.sh && bash linuxgsm.sh dodserver
```

### Kickstarting Server Installation

Initiate the installation process for your server:

```bash
./dodserver install
```

---

## Server Configuration

### Fine-Tuning LinuxGSM

To ensure optimal performance, adjust the LinuxGSM settings as follows:

1. **Template Configuration:**

    ```bash
    cp -rf lgsm/config-lgsm/dodserver/_default.cfg lgsm/config-lgsm/dodserver/dodserver.cfg
    ```

2. **Configuration Modification:**

    ```bash
    nano lgsm/config-lgsm/dodserver/dodserver.cfg
    ```

    Modify `startparameters` to include `-addons` for additional content and adjust `maxplayers` to `32`.

### Verifying Configuration Success

Conduct a pre-launch test to confirm your configurations:

```bash
./dodserver start && ./dodserver stop
```

### Completing Your Server Setup

#### Personalizing Server Settings

Customize your server to fit your preferences:

```bash
nano serverfiles/dod/dodserver.cfg
```

Change settings like `hostname` to your desired server name.

#### Activating Your Server

Get your server up and running:

```bash
./dodserver start
```

#### Confirming Server Status

Ensure your server is operational:

```bash
./dodserver monitor
```

Your Day of Defeat server is now set up and ready for action. Welcome your players to the battleground!