**1. [Install packages](#install-packages)**  
**2. [Download Volatility](#download-volatility)**  
**3. [Install MalConfScan](#install-malconfscan)**  

## Install packages
  If you do not have Yara, please check [this page](https://yara.readthedocs.io/en/v3.9.0/gettingstarted.html#compiling-and-installing-yara) and install it.  
  Volatility only supports Python2. If you do not have Python2, please install it.  

## Download Volatility

1. Download the [Volatility source code](https://www.volatilityfoundation.org/releases).

2. Extract the Volatility source code from the zip or tar.gz file.
  ```shell
  $ wget http://downloads.volatilityfoundation.org/releases/2.6/volatility-2.6.zip
  $ unzip volatility-2.6.zip
  ```

  or cloning from Github.

  ```shell
  $ git clone https://github.com/volatilityfoundation/volatility.git
  ```
## Install MalConfScan
1. Clone MalConfScan Github repository
  ```shell
  $ git clone https://github.com/JPCERTCC/MalConfScan.git
  ```

2. Install Python requirements
  ```shell
  $ pip install -r MalConfScan/requirements.txt
  ```

3. Copy MalConfScan to Volatility Plug-in folder
  ```shell
  $ cd MalConfScan
  $ cp -R malconfscan.py utils yara [Extract Volatility Folder]/volatility/plugins/malware
  ```

  For Volatility on Linux, please refer to the [Volatility wiki](https://github.com/volatilityfoundation/volatility/wiki/Installation#installing-volatility).