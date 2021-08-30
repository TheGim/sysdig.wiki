# Sysdig for Raspberry Pi 3/4

Clone this Fork

**Schritt 1**

*installing the Linux Header*
```
sudo apt install -y g++ linux-headers cmake libelf-dev pkg-config
```

**Step 2**

*installing dependencies*
```
sudo apt install liblua5.1-dev libtbb-dev libjsoncpp-dev libb64-dev glibc-source libc-ares-dev libjq-dev libgrpc++-dev protobuf-compiler-grpc libcurl4-3. openssl-dev libssl-dev -y
```
**Step 3**

*creating build-folder*
```
mkdir sysdig/build && cd sysdig/build
```
***Step 4***

*Running cmake script with following parameters*
```
cmake -DUSE_BUNDLED_DEPS=Off ..
```

**Step 5**

*run make to build the Programm*
```
make
```
**Step 5**
```
make install
```