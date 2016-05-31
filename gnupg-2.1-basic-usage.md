   user@laptop:~$ `rm -rf ~/.egpg/`

   user@laptop:~$ `egpg`

    No directory '/home/user/.egpg'
    Try first: egpg init


   user@laptop:~$ `egpg init`

    mkdir: created directory '/home/user/.egpg'

    Appended the following lines to '/home/user/.bashrc':
    ---------------8<---------------
    ### start egpg config
    export GPG_TTY=$(tty)
    export EGPG_DIR="/home/user/.egpg"
    #export GNUPGHOME="/home/user/.egpg/.gnupg"
    ### end egpg config
    --------------->8---------------
    Please reload it to enable the new config:
        source "/home/user/.bashrc"


   user@laptop:~$ `source "/home/user/.bashrc"`

   user@laptop:~$ `egpg`

    EasyGnuPG 2.1-0.9    ( https://github.com/dashohoxha/egpg )

    EGPG_DIR="/home/user/.egpg"
    GNUPGHOME="/home/user/.egpg/.gnupg"
    DONGLE=""
    KEYSERVER="hkp://keys.gnupg.net"
    GPG_TTY="/dev/pts/20"
    SHARE=no
    DEBUG=no

    No valid key found.

    Try first:  egpg key gen
           or:  egpg key fetch
           or:  egpg key restore
           or:  egpg key recover


   user@laptop:~$ `egpg key gen test@example.org "Test User"`

    Creating a new key.

    Enter passphrase for the new key: 
    Retype the passphrase of the key: 
    Please enter the passphrase to unlock the OpenPGP secret key:
    "Test User <test@example.org>"
    4096-bit RSA key, ID 55FA7A73FD847AF1,
    created 2016-05-29.

    Passphrase: 

    gpg: marginals needed: 3  completes needed: 1  trust model: PGP
    gpg: depth: 0  valid:   1  signed:   0  trust: 0-, 0q, 0n, 0m, 0f, 1u
    gpg: next trustdb check due at 2016-06-29
    id: 55FA7A73FD847AF1
    uid: Test User <test@example.org>
    fpr: 74E4 1805 1992 F203 E3AB BD88 55FA 7A73 FD84 7AF1 
    trust: ultimate
    sign: 55FA7A73FD847AF1 2016-05-29 2016-06-29 
    decr: 63ED1339BF9FFD7B 2016-05-29 2016-06-29 

    Revocation certificate is at: 
        "/home/user/.egpg/.gnupg/openpgp-revocs.d/74E418051992F203E3ABBD8855FA7A73FD847AF1.rev"
        "/home/user/.egpg/.gnupg/openpgp-revocs.d/74E418051992F203E3ABBD8855FA7A73FD847AF1.rev.pdf"


   user@laptop:~$ `egpg info`

    EasyGnuPG 2.1-0.9    ( https://github.com/dashohoxha/egpg )

    EGPG_DIR="/home/user/.egpg"
    GNUPGHOME="/home/user/.egpg/.gnupg"
    DONGLE=""
    KEYSERVER="hkp://keys.gnupg.net"
    GPG_TTY="/dev/pts/21"
    SHARE=no
    DEBUG=no

    id: 55FA7A73FD847AF1
    uid: Test User <test@example.org>
    fpr: 74E4 1805 1992 F203 E3AB BD88 55FA 7A73 FD84 7AF1 
    trust: ultimate
    sign: 55FA7A73FD847AF1 2016-05-29 2016-06-29 
    decr: 63ED1339BF9FFD7B 2016-05-29 2016-06-29 


   user@laptop:~$ `egpg key`

    id: 55FA7A73FD847AF1
    uid: Test User <test@example.org>
    fpr: 74E4 1805 1992 F203 E3AB BD88 55FA 7A73 FD84 7AF1 
    trust: ultimate
    sign: 55FA7A73FD847AF1 2016-05-29 2016-06-29 
    decr: 63ED1339BF9FFD7B 2016-05-29 2016-06-29 


   user@laptop:~$ `egpg key fpr`

    74E4 1805 1992 F203 E3AB BD88 55FA 7A73 FD84 7AF1


   user@laptop:~$ `egpg key renew 1 year`

    id: 55FA7A73FD847AF1
    uid: Test User <test@example.org>
    fpr: 74E4 1805 1992 F203 E3AB BD88 55FA 7A73 FD84 7AF1 
    trust: ultimate
    sign: 55FA7A73FD847AF1 2016-05-29 2017-05-29 
    decr: 63ED1339BF9FFD7B 2016-05-29 2017-05-29 


   user@laptop:~$ `echo "This is a test message." > test.txt`

   user@laptop:~$ `egpg seal test.txt`

    Please enter the passphrase to unlock the OpenPGP secret key:
    "Test User <test@example.org>"
    4096-bit RSA key, ID 55FA7A73FD847AF1,
    created 2016-05-29.

    Passphrase: 


   user@laptop:~$ `egpg open test.txt.sealed`

    gpg: keyserver option 'verbose' is unknown
    Please enter the passphrase to unlock the OpenPGP secret key:
    "Test User <test@example.org>"
    4096-bit RSA key, ID 63ED1339BF9FFD7B,
    created 2016-05-29 (main key ID 55FA7A73FD847AF1).

    Passphrase: 
    gpg: Signature made Sun 29 May 2016 09:26:41 PM CEST
    gpg:                using RSA key 55FA7A73FD847AF1
    gpg: Good signature from "Test User <test@example.org>" [ultimate]


   user@laptop:~$ `egpg sign test.txt`

    Please enter the passphrase to unlock the OpenPGP secret key:
    "Test User <test@example.org>"
    4096-bit RSA key, ID 55FA7A73FD847AF1,
    created 2016-05-29.

    Passphrase: 


   user@laptop:~$ `egpg verify test.txt.signature`

    gpg: Signature made Sun 29 May 2016 09:28:22 PM CEST
    gpg:                using RSA key 55FA7A73FD847AF1
    gpg: Good signature from "Test User <test@example.org>" [ultimate]


   user@laptop:~$ `egpg key revoke`

    Revocation will make your current key useless.
    You'll need to generate a new one.
    Are you sure about this? [y/N] y


   user@laptop:~$ `egpg key ls`

    No valid key found.

    Try first:  egpg key gen
           or:  egpg key fetch
           or:  egpg key restore
           or:  egpg key recover

   user@laptop:~$ `rm -rf ~/.egpg/`
