# Install required packages

```bash
sudo apt install -y git build-essential m4 pkg-config autoconf libtool libssl-dev libcurl4-openssl-dev zlib1g-dev freeglut3-dev libxmu-dev libxi-dev libjpeg-dev libxss-dev libwxgtk3.2-dev libwxgtk-webview3.2-dev libnotify-dev libxcb-util-dev libx11-dev libgtk-3-dev
```

# Get the BOINC source code

```bash
git clone https://github.com/BOINC/boinc.git
```

# Build the BOINC client

```bash
cd boinc
./_autosetup
./configure --disable-server --enable-manager --enable-client
make
```