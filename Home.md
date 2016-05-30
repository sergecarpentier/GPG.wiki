# GPG
## Informations environnement

http://safecurves.cr.yp.to/ <br>
https://blog.effigies.us/ssh-authentication-with-openpgp/

## Pré-Requis
`$ sudo apt-get install transfig`


## Installation des composants GPG lasted Version

`$ git clone git://git.gnupg.org/gnupg.git`<br>
`$ cd gnupg`<br>
`$ ./autogen.sh`<br> 
`$ sudo ./configure --sysconfdir=/etc --enable-maintainer-mode  && sudo make`<br> 

## Création des clés

`$ gpg --expert --gen-key`