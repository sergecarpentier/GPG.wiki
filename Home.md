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

`[user@work-fed23 bin]$` _**gpg --expert --gen-key**_ <br>
 `gpg (GnuPG) 1.4.20; Copyright (C) 2015 Free Software Foundation, Inc.`<br>
 `This is free software: you are free to change and redistribute it.`<br>
 `There is NO WARRANTY, to the extent permitted by law.`<br>
<br>
<br>
` Please select what kind of key you want:`<br>
`   (1) RSA and RSA (default)`<br>
`   (2) DSA and Elgamal`<br>
`   (3) DSA (sign only)`<br>
`   (4) RSA (sign only)`<br>
`   (7) DSA (set your own capabilities)`<br>
`   (8) RSA (set your own capabilities)`<br>
<br>
` Your selection? 1`<br>
<br>
` RSA keys may be between 1024 and 4096 bits long.`<br>
` What keysize do you want? (2048) 4096`<br>
<br>
` Requested keysize is 4096 bits`<br>
<br>
` RSA keys may be between 1024 and 4096 bits long.`<br>
` What keysize do you want for the subkey? (2048) 4096`<br>
<br>
` Requested keysize is 4096 bits`<br>
<br>
` Please specify how long the key should be valid.`<br>
`         0 = key does not expire`<br>
`      <n>  = key expires in n days`<br>
`      <n>w = key expires in n weeks`<br>
`      <n>m = key expires in n months`<br>
`      <n>y = key expires in n years`<br>
<br>
` Key is valid for? (0) 0`<br>
` Key does not expire at all`<br>
<br>
` Is this correct? (y/N) y`<br>
<br>
` You need a user ID to identify your key; the software constructs the user ID`<br>
` from the Real Name, Comment and Email Address in this form:`<br>
`     "Heinrich Heine (Der Dichter) <heinrichh@duesseldorf.de>"`<br>
<br>
` Real name: Serge Carpentier`<br>
` Email address: serge.carpentier.pratic@notaires.fr`<br>
` Comment: `<br>
` You selected this USER-ID:`<br>
`     "Serge Carpentier <serge.carpentier.pratic@notaires.fr>"`<br>
<br>
` Change (N)ame, (C)omment, (E)mail or (O)kay/(Q)uit? o`<br>
<br>
` You need a Passphrase to protect your secret key.`<br>
 <br>
` We need to generate a lot of random bytes. It is a good idea to perform`<br>
` some other action (type on the keyboard, move the mouse, utilize the`<br>
` disks) during the prime generation; this gives the random number`<br>
` generator a better chance to gain enough entropy.`<br>
<br>
` ..............+++++`<br>
` .....+++++`<br>
` We need to generate a lot of random bytes. It is a good idea to perform`<br>
` some other action (type on the keyboard, move the mouse, utilize the`<br>
` disks) during the prime generation; this gives the random number`<br>
` generator a better chance to gain enough entropy.`<br>
` .+++++`<br>
` ......+++++`<br>
<br>
` gpg: key DFBBF99D marked as ultimately trusted`<br>
` public and secret key created and signed.`<br>
 <br>
` gpg: checking the trustdb`<br>
` gpg: public key of ultimately trusted key 60BEB820 not found`<br>
` gpg: 3 marginal(s) needed, 1 complete(s) needed, PGP trust model`<br>
` gpg: depth: 0  valid:   2  signed:   0  trust: 0-, 0q, 0n, 0m, 0f, 2u`<br>
` pub   4096R/DFBBF99D 2016-05-30`<br>
`      Key fingerprint = 9147 BECF 4727 8D97 93FF  D13E F8F5 557E DFBB F99D`<br>
` uid                  Serge Carpentier <serge.carpentier.pratic@notaires.fr>`<br>
` sub   4096R/24A2D692 2016-05-30`<br>