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

`[user@work-fed23 bin]$ gpg --expert --gen-key
 gpg (GnuPG) 1.4.20; Copyright (C) 2015 Free Software Foundation, Inc.
 This is free software: you are free to change and redistribute it.
 There is NO WARRANTY, to the extent permitted by law.
 
 Please select what kind of key you want:
   (1) RSA and RSA (default)
   (2) DSA and Elgamal
   (3) DSA (sign only)
   (4) RSA (sign only)
   (7) DSA (set your own capabilities)
   (8) RSA (set your own capabilities)
 Your selection? 1
 RSA keys may be between 1024 and 4096 bits long.
 What keysize do you want? (2048) 4096
 Requested keysize is 4096 bits
 RSA keys may be between 1024 and 4096 bits long.
 What keysize do you want for the subkey? (2048) 4096
 Requested keysize is 4096 bits
 Please specify how long the key should be valid.
         0 = key does not expire
      <n>  = key expires in n days
      <n>w = key expires in n weeks
      <n>m = key expires in n months
      <n>y = key expires in n years
 Key is valid for? (0) 0
 Key does not expire at all
 Is this correct? (y/N) y

 You need a user ID to identify your key; the software constructs the user ID
 from the Real Name, Comment and Email Address in this form:
     "Heinrich Heine (Der Dichter) <heinrichh@duesseldorf.de>"

 Real name: Serge Carpentier
 Email address: serge.carpentier.pratic@notaires.fr
 Comment: 
 You selected this USER-ID:
     "Serge Carpentier <serge.carpentier.pratic@notaires.fr>"

 Change (N)ame, (C)omment, (E)mail or (O)kay/(Q)uit? o
 You need a Passphrase to protect your secret key.
 
 We need to generate a lot of random bytes. It is a good idea to perform
 some other action (type on the keyboard, move the mouse, utilize the
 disks) during the prime generation; this gives the random number
 generator a better chance to gain enough entropy.
 ..............+++++
 .....+++++
 We need to generate a lot of random bytes. It is a good idea to perform
 some other action (type on the keyboard, move the mouse, utilize the
 disks) during the prime generation; this gives the random number
 generator a better chance to gain enough entropy.
 .+++++
 ......+++++
 gpg: key DFBBF99D marked as ultimately trusted
 public and secret key created and signed.
 
 gpg: checking the trustdb
 gpg: public key of ultimately trusted key 60BEB820 not found
 gpg: 3 marginal(s) needed, 1 complete(s) needed, PGP trust model
 gpg: depth: 0  valid:   2  signed:   0  trust: 0-, 0q, 0n, 0m, 0f, 2u
 pub   4096R/DFBBF99D 2016-05-30
      Key fingerprint = 9147 BECF 4727 8D97 93FF  D13E F8F5 557E DFBB F99D
 uid                  Serge Carpentier <serge.carpentier.pratic@notaires.fr>
 "sub   4096R/24A2D692 2016-05-30"