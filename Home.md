# GPG
## Informations environnement

http://safecurves.cr.yp.to/

## Pré-Requis
`$ sudo apt-get install transfig`


## Installation des composants GPG lasted Version

`$ git clone git://git.gnupg.org/gnupg.git`<br>
`$ cd gnupg`<br>
`$ ./autogen.sh`<br> 
`$ sudo ./configure --sysconfdir=/etc --enable-maintainer-mode  && sudo make`<br> 