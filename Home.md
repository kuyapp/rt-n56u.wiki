```
apt-get -y update
apt-get -y install git
cd /opt
git clone https://github.com/kuyapp/rt-n56u.git
apt-get -y install build-essential gawk pkg-config gettext automake autoconf libtool bison flex zlib1g-dev libgmp3-dev libmpfr-dev libmpc-dev texinfo mc autopoint
cd /opt/rt-n56u/toolchain-mipsel
./clean_sources
./clean_toolchain
./build_toolchain

rm /opt/rt-n56u/trunk/.config
cp /opt/rt-n56u/k2.config /opt/rt-n56u/trunk/.config

cd /opt/rt--n56u/trunk/
./clear_tree
./build_firmware
```