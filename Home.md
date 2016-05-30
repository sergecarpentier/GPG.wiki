# GPG
## Informations environnement

http://safecurves.cr.yp.to/ <br>
https://blog.effigies.us/ssh-authentication-with-openpgp/<br>
http://www.bootc.net/archives/2013/06/09/my-perfect-gnupg-ssh-agent-setup/<br>

## Pré-Requis
`$ sudo apt-get install transfig`

## Installation des composants GPG lasted Version

`$ git clone git://git.gnupg.org/gnupg.git`<br>
`$ cd gnupg`<br>
`$ ./autogen.sh`<br> 
`$ sudo ./configure --sysconfdir=/etc --enable-maintainer-mode  && sudo make`<br> 

## Création d'un jeu de clés

`[user@work-fed23 bin]$` **gpg --expert --gen-key**<br>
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
` Your selection?` **1**<br>
<br>
` RSA keys may be between 1024 and 4096 bits long.`<br>
` What keysize do you want? (2048)` **4096**<br>
<br>
` Requested keysize is 4096 bits`<br>
<br>
` RSA keys may be between 1024 and 4096 bits long.`<br>
` What keysize do you want for the subkey? (2048)` **4096**<br>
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
` Key is valid for? (0)` **0**<br>
` Key does not expire at all`<br>
<br>
` Is this correct? (y/N)` **y**<br>
<br>
` You need a user ID to identify your key; the software constructs the user ID`<br>
` from the Real Name, Comment and Email Address in this form:`<br>
`     "Heinrich Heine (Der Dichter) <heinrichh@duesseldorf.de>"`<br>
<br>
` Real name: `**John Cisco**<br>
` Email address:` **john.cisco@acme.tld**<br>
` Comment: `<br>
` You selected this USER-ID:`<br>
`    ` "_John Cisco <john.cisco@acme.tld>_"<br>
<br>
` Change (N)ame, (C)omment, (E)mail or (O)kay/(Q)uit?` **o**<br>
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
` gpg: key 82410E09 marked as ultimately trusted`<br>
` public and secret key created and signed.`<br>
 <br>
` gpg: checking the trustdb`<br>
` gpg: public key of ultimately trusted key 60BEB820 not found`<br>
` gpg: 3 marginal(s) needed, 1 complete(s) needed, PGP trust model`<br>
` gpg: depth: 0  valid:   2  signed:   0  trust: 0-, 0q, 0n, 0m, 0f, 2u`<br>
` pub   `_**4096R/82410E09**_ `2016-05-30`<br>
`      Key fingerprint = `_**887F 19EE 708B 0ED9 24E6  9606 A92A 5FE9 8241 0E09**_<br>
` uid                ` _**John Cisco john.cisco@acme.tld**_<br>
` sub   `_**4096R/DC66D95D**_ 2016-05-30`<br>

## Ajout des sous clés de Signature et d'Authentification

`[user@work-fed23 ~]$` **gpg --expert --edit-key 82410E09**<br>
`gpg (GnuPG) 1.4.20; Copyright (C) 2015 Free Software Foundation, Inc.`<br>
`This is free software: you are free to change and redistribute it.`<br>
`There is NO WARRANTY, to the extent permitted by law.`<br>
<br>
`Secret key is available.`<br>
<br>
`pub  4096R/82410E09  created: 2016-05-30  expires: never       usage:` **SC**  <br>
                     `trust: ultimate      validity: ultimate`<br>
`sub  4096R/DC66D95D  created: 2016-05-30  expires: never       usage:` **E**   <br>
`[ultimate] (1). John Cisco <john.cisco@acme.tld>`<br>

### Clé de Signature

`gpg> addkey` <br>
`Key is protected.` <br>
 <br>
`You need a passphrase to unlock the secret key for` <br>
`user: "John Cisco <john.cisco@acme.tld>"` <br>
`4096-bit RSA key, ID 82410E09, created 2016-05-30` <br>
 <br>
`Please select what kind of key you want:` <br>
   `(3) DSA (sign only)` <br>
   `(4) RSA (sign only)` <br>
   `(5) Elgamal (encrypt only)` <br>
   `(6) RSA (encrypt only)` <br>
   `(7) DSA (set your own capabilities)` <br>
   `(8) RSA (set your own capabilities)` <br>
`Your selection?` **8** <br>
<br>
`Possible actions for a RSA key: Sign Encrypt Authenticate `<br>
`Current allowed actions:` _Sign Encrypt_ <br>
<br>
   `(S) Toggle the sign capability`<br>
   `(E) Toggle the encrypt capability`<br>
   `(A) Toggle the authenticate capability`<br>
   `(Q) Finished`<br>
<br>
`Your selection?` **E**<br>
<br>
`Possible actions for a RSA key: Sign Encrypt Authenticate `<br>
`Current allowed actions:` _Sign_ <br>
<br>
   `(S) Toggle the sign capability`<br>
   `(E) Toggle the encrypt capability`<br>
   `(A) Toggle the authenticate capability`<br>
   `(Q) Finished`<br>
<br>
`Your selection?` **Q**<br>
`RSA keys may be between 1024 and 4096 bits long.`<br>
`What keysize do you want? (2048)` **4096**<br>
`Requested keysize is 4096 bits`<br>
<br>
`Please specify how long the key should be valid.`<br>
         `0 = key does not expire`<br>
      `<n>  = key expires in n days`<br>
      `<n>w = key expires in n weeks`<br>
      `<n>m = key expires in n months`<br>
      `<n>y = key expires in n years`<br>
`Key is valid for? (0)` **0**<br>
`Key does not expire at all`<br>
`Is this correct? (y/N)` **y**<br>
`Really create? (y/N)` **y**<br>
`We need to generate a lot of random bytes. It is a good idea to perform`<br>
`some other action (type on the keyboard, move the mouse, utilize the`<br>
`disks) during the prime generation; this gives the random number`<br>
`generator a better chance to gain enough entropy.`<br>
`.....+++++`<br>
`...+++++`<br>
<br>
`pub  4096R/82410E09  created: 2016-05-30  expires: never       usage:` **SC**  <br>
                     `trust: ultimate      validity: ultimate`<br>
`sub  4096R/DC66D95D  created: 2016-05-30  expires: never       usage:` **E**   <br>
`sub  4096R/57F0456C  created: 2016-05-30  expires: never       usage:` **S**   <br>
`[ultimate] (1). John Cisco <john.cisco@acme.tld>`<br>

### Clé d'Authentification
<br>
`gpg>` **addkey** <br>
`Key is protected.`<br>
<br>
`You need a passphrase to unlock the secret key for`<br>
`user: "John Cisco <john.cisco@acme.tld>"`<br>
`4096-bit RSA key, ID 82410E09, created 2016-05-30`<br>
<br>
`Please select what kind of key you want:`<br>
   `(3) DSA (sign only)`<br>
   `(4) RSA (sign only)`<br>
   `(5) Elgamal (encrypt only)`<br>
   `(6) RSA (encrypt only)`<br>
   `(7) DSA (set your own capabilities)`<br>
   `(8) RSA (set your own capabilities)`<br>
`Your selection?` **8**<br>
<br>
`Possible actions for a RSA key: Sign Encrypt Authenticate `<br>
`Current allowed actions:` _Sign Encrypt_ <br>
<br>
   `(S) Toggle the sign capability`<br>
   `(E) Toggle the encrypt capability`<br>
   `(A) Toggle the authenticate capability`<br>
   `(Q) Finished`<br>
<br>
`Your selection?` **S**<br>
<br>
`Possible actions for a RSA key: Sign Encrypt Authenticate `<br>
`Current allowed actions:` _Encrypt_ <br>
<br>
   `(S) Toggle the sign capability`<br>
   `(E) Toggle the encrypt capability`<br>
   `(A) Toggle the authenticate capability`<br>
   `(Q) Finished`<br>
<br>
`Your selection?` **E**<br>
<br>
`Possible actions for a RSA key: Sign Encrypt Authenticate `<br>
`Current allowed actions: `<br>
<br>
   `(S) Toggle the sign capability`<br>
   `(E) Toggle the encrypt capability`<br>
   `(A) Toggle the authenticate capability`<br>
   `(Q) Finished`
<br>
`Your selection?` **A**<br>
<br>
`Possible actions for a RSA key: Sign Encrypt Authenticate `<br>
`Current allowed actions:` _Authenticate_ <br>
<br>
   `(S) Toggle the sign capability`<br>
   `(E) Toggle the encrypt capability`<br>
   `(A) Toggle the authenticate capability`<br>
   `(Q) Finished`<br>
<br>
`Your selection?` **Q**<br>
`RSA keys may be between 1024 and 4096 bits long.`<br>
`What keysize do you want? (2048)` **4096**<br>
`Requested keysize is 4096 bits`<br>
`Please specify how long the key should be valid.`<br>
         `0 = key does not expire`<br>
      `<n>  = key expires in n days`<br>
      `<n>w = key expires in n weeks`<br>
      `<n>m = key expires in n months`<br>
      `<n>y = key expires in n years`<br>
`Key is valid for? (0)` **0**<br>
`Key does not expire at all`<br>
`Is this correct? (y/N)` **y**<br>
`Really create? (y/N)` **y**<br>
`We need to generate a lot of random bytes. It is a good idea to perform`<br>
`some other action (type on the keyboard, move the mouse, utilize the`<br>
`disks) during the prime generation; this gives the random number`<br>
`generator a better chance to gain enough entropy.`<br>
`......+++++`<br>
`+++++`<br>
<br>
`pub  4096R/82410E09  created: 2016-05-30  expires: never       usage:` **SC** <br>
                     `trust: ultimate      validity: ultimate`<br>
`sub  4096R/DC66D95D  created: 2016-05-30  expires: never       usage:` **E**   <br>
`sub  4096R/57F0456C  created: 2016-05-30  expires: never       usage:` **S**   <br>
`sub  4096R/CEA5CE49  created: 2016-05-30  expires: never       usage:` **A**   <br>
`[ultimate] (1). John Cisco <john.cisco@acme.tld>`<br>
