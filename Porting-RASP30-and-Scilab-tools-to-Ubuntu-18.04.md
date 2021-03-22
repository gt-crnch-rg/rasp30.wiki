
## Fixing library errors on Ubuntu 18 with Scilab binaries

If you download and install the Scilab 5.5.2 binary file, you will likely run into the following error:

```
scilab-bin: /opt/fpaa/scilab-5.4.1/lib/thirdparty/libz.so.1: version `ZLIB_1.2.9' not found (required by /usr/lib/x86_64-linux-gnu/libpng16.so.16)
scilab-bin: /opt/fpaa/scilab-5.4.1/lib/thirdparty/libz.so.1: version `ZLIB_1.2.3.4' not found (required by /usr/lib/x86_64-linux-gnu/libpng16.so.16)
```

The easiest solution seems to be to pull these zlib versions, compile, and add them to the list of available libraries. 
```
wget https://zlib.net/fossils/zlib-1.2.9.tar.gz
#Compile and install in /usr/local
./configure
make
sudo make install
sudo ldconfig
#Repeat for 1.2.3.4 version
```