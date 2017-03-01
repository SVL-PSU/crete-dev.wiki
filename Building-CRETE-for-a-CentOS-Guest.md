# Disclaimer
This is an un-official guide for building CRETE for a CentOS guest. CRETE does not officially support CentOS. This guide is only provided here in the hopes that it will be helpful for those who find themselves in need to build CRETE on CentOS.

# Applicability
This guide was written using the master branch of CRETE as of 02/28/17.

The version of CentOS used is 7.2.

# Steps

### Install dependencies
```bash
sudo yum update
sudo yum install elfutils-libelf-devel
sudo yum groupinstall "Development Tools"
```
### Get Guest Directory
There are a number of ways to achieve this. The simplest (albiet space-inefficient) is just to clone the whole repo:
```bash
git clone https://github.com/SVL-PSU/crete-dev.git
```

### Build
```bash
mkdir guest-build
cd guest-build
cmake ../crete-dev/front-end/guest -DCMAKE_CXX_COMPILER=g++
```

### Configure Environment
Configure environmental variables, ASLR, etc. as per README.md :: Other Guest OS Configurations. Note that ```.bashrc``` is named ```.bash_profile```.

# Troubleshooting
No Network Connection
> ```sudo dhclient```