``` bash
sudo apt update
```

``` bash
sudo apt install build-essential autoconf automake libxmu-dev gcc git
```

``` bash
gedit /etc/apt/sources.list
```

Add this line
``` bash
deb http://in.archive.ubuntu.com/ubuntu/ bionic main universe
```

``` bash
sudo apt update
```

## For any GPG error, include the following command:
``` bash
sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-keys {PUBLIC KEY/NO_PUBKEY}
```

``` bash
sudo apt update
```

``` bash
sudo apt install gcc-4.8 g++-4.8
```

## Prerequisites:
Download N2 simulator 

``` bash
git clone https://github.com/MaDycloud-MD/ns-allinone-2.35.git
```
    
``` bash
./install
```


## Later: {CHANGE YOUR_USERNAME TO ubuntu/machine USERNAME}

``` bash
gedit ~/.bashrc
```

## ADD THIS LINES ↓
``` bash
export PATH=$PATH:/home/YOUR_USERNAME/ns-allinone-2.35/bin:/home/YOUR_USERNAME/ns-allinone-2.35/tcl8.5.10/unix:/home/YOUR_USERNAME/ns-allinone-2.35/tk8.5.10/unix
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/home/YOUR_USERNAME/ns-allinone-2.35/otcl-1.14:/home/YOUR_USERNAME/ns-allinone-2.35/lib
```

``` bash
source ~/.bashrc 
```

