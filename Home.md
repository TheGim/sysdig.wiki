# Sysdig for Raspberry Pi 3/4

Clone this Fork

**Schritt 1**

*Installing the Linux Header*
```
sudo apt install -y g++ linux-headers cmake libelf-dev pkg-config
```

**Step 2**
```
sudo apt install liblua5.1-dev libtbb-dev libjsoncpp-dev libb64-dev glibc-source libc-ares-dev libjq-dev libgrpc++-dev protobuf-compiler-grpc libcurl4-3. openssl-dev libssl-dev -y
```
4. mkdir sysdig/build && cd sysdig/build
5. cmake -DUSE_BUNDLED_DEPS=Off ..
6. make
7. make install