# Install required packages

```bash
sudo apt install -y \
    git \
    build-essential \
    m4 \
    pkg-config \
    autoconf \
    libtool \
    libssl-dev \
    libcurl4-openssl-dev \
    zlib1g-dev \
    freeglut3-dev \
    libxmu-dev \
    libxi-dev \
    libjpeg-dev \
    libxss-dev \
    libwxgtk3.2-dev \
    libwxgtk-webview3.2-dev \
    libnotify-dev \
    libxcb-util-dev \
    libx11-dev \
    libgtk-3-dev
```

# Get the BOINC source code

```bash
git clone https://github.com/BOINC/boinc.git
```

# Build the BOINC client and manager

```bash
cd boinc
./_autosetup
./configure --disable-server --enable-manager --enable-client
make
```

# Watch video on YouTube
[![Watch the video on YouTube](https://img.youtube.com/vi/M0yon6LiESA/0.jpg)](https://www.youtube.com/watch?v=M0yon6LiESA)