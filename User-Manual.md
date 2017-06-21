*) note, this gpu-server has no internet connection, so you may only be able to download things in portal and send through winscp (available on your gateway-c4r resources)

## Account
Your account should be available as follows:

user@c4r-gpu1 via putty or Remote Desktop GPU1 (please also ask Rob, if you could not find this on your page) on https://gateway-c4r/RDWeb

* Connecting via Putty terminal
```
ssh user@c4r-gpu1
```
* Connecting via remote desktop:
open terminal and ssh to server
* Check list of modules available (contact @tita, if you need additional packages/libraries)
```
module avail
```
* should output a list, such as
```

--------------------------- /opt/sw/modules/versions ---------------------------
3.2.10

------------------------- /opt/sw/modules/modulefiles --------------------------
dot                    module-git             python/2.7.13(2.7)
gcc/5.4.0(default)     module-info            python/3.5.3(3.5)
git/2.7.4(default)     modules                python/3.6.0(3.6)
gnuplot/5.0.6(default) null                   sublime/3(default)
miniconda/2(default)   python/2.7.12(default) use.own

``` 
* if you get an error, such as:
```
module command is not found
```
* source to binary file of module - and add it to your ~\.bashrc if necessary
```
source \etc\profile.d\modules.sh
```

* Listing module you use
```
module list
```
* and it should produce list:
```
Currently Loaded Modulefiles:
  1) null                   2) miniconda/2(default)   3) git/2.7.4(default)
```

## Text editor
Vim terminal (vi command) and nano command are our default editors in this server. 
If you need high-level (or low-level) IDE --the manual installation almost made me given up, but anyhow-- , you can just type on your terminal:.
```
module load sublime/3
sublime
```
or 
```
gedit
```
or
```
emacs
```

## Using Python
* We suggest you choose miniconda or anaconda package here
```
module load miniconda/2
```
## Using Tensorflow
* Load miniconda module and activate tensorflow environment

```
module load miniconda/2
source activate tfenv

```
* And deactivate it after you are done
```
source deactivate tfenv
```
