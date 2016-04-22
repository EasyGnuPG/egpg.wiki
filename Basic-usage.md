   Some basic usage is demonstrated on the examples below.

   user@laptop:~$ `rm -rf ~/.egpg/`

   user@laptop:~$ `egpg`

    No directory '/home/user/.egpg'
    Try first: egpg init


   user@laptop:~$ `egpg init`

    mkdir: created directory ‘/home/user/.egpg’

    Appended the following lines to '/home/user/.bashrc':
    ---------------8<---------------
    ### start egpg config
    export EGPG_DIR="/home/user/.egpg"
    # Does ".gpg-agent-info" exist and points to gpg-agent process accepting signals?
    if ! test -f "$EGPG_DIR/.gpg-agent-info" \
    || ! kill -0 $(cut -d: -f 2 "$EGPG_DIR/.gpg-agent-info") 2>/dev/null
    then
        gpg-agent --daemon --no-grab --quiet \
            --options "$EGPG_DIR/gpg-agent.conf" \
            --pinentry-program /usr/bin/pinentry \
            --write-env-file "$EGPG_DIR/.gpg-agent-info" > /dev/null
    fi
    ### end egpg config
    --------------->8---------------
    Please realod it to enable the new config:
        source "/home/user/.bashrc"


   user@laptop:~$ `source "/home/user/.bashrc"`

   user@laptop:~$ `egpg`

    EasyGnuPG v0.9    ( https://github.com/dashohoxha/egpg )

    EGPG_DIR="/home/user/.egpg"
    GNUPGHOME="/home/user/.egpg/.gnupg"
    DONGLE=""
    KEYSERVER="hkp://keys.gnupg.net"
    GPG_AGENT_INFO="/tmp/gpg-05l0Kb/S.gpg-agent:13943:1"
    GPG_TTY="/dev/pts/8"
    SHARE=no
    DEBUG=no
    gpg: keyring `/home/user/.egpg/.gnupg/secring.gpg' created
    gpg: keyring `/home/user/.egpg/.gnupg/pubring.gpg' created
    gpg: /home/user/.egpg/.gnupg/trustdb.gpg: trustdb created

    No valid key found.

    Try first:  egpg key gen
           or:  egpg key fetch
           or:  egpg key restore
           or:  egpg key recover


   user@laptop:~$ `egpg key gen test@example.org "Test User"`

    Creating a new key.

    Enter passphrase for the new key: 
    Retype the passphrase of the key: 
    gpg: key 0D6282D1 marked as ultimately trusted
    gpg: checking the trustdb
    gpg: 3 marginal(s) needed, 1 complete(s) needed, PGP trust model
    gpg: depth: 0  valid:   1  signed:   0  trust: 0-, 0q, 0n, 0m, 0f, 1u
    gpg: next trustdb check due at 2016-05-22

    Excellent! You created a fresh GPG key. Here's what it looks like:

    id: 4A8872C20D6282D1
    uid: Test User <test@example.org>
    fpr: 515B 8C7D 8106 0DC6 E6E8 F28F 4A88 72C2 0D62 82D1 
    trust: ultimate
    cert: 4A8872C20D6282D1 2016-04-22 2016-05-22 
    auth: CEA9603E528CED7D 2016-04-22 2016-05-22 
    sign: 253F0000B8264D90 2016-04-22 2016-05-22 
    encr: A29A4814128F99FF 2016-04-22 2016-05-22 

    Creating a revocation certificate.
    Revocation certificate saved at: 
        "/home/user/.egpg/4A8872C20D6282D1.revoke"


   user@laptop:~$ `egpg info`

    EasyGnuPG v0.9    ( https://github.com/dashohoxha/egpg )

    EGPG_DIR="/home/user/.egpg"
    GNUPGHOME="/home/user/.egpg/.gnupg"
    DONGLE=""
    KEYSERVER="hkp://keys.gnupg.net"
    GPG_AGENT_INFO="/tmp/gpg-05l0Kb/S.gpg-agent:13943:1"
    GPG_TTY="/dev/pts/8"
    SHARE=no
    DEBUG=no

    id: 4A8872C20D6282D1
    uid: Test User <test@example.org>
    fpr: 515B 8C7D 8106 0DC6 E6E8 F28F 4A88 72C2 0D62 82D1 
    trust: ultimate
    cert: 4A8872C20D6282D1 2016-04-22 2016-05-22 
    auth: CEA9603E528CED7D 2016-04-22 2016-05-22 
    sign: 253F0000B8264D90 2016-04-22 2016-05-22 
    encr: A29A4814128F99FF 2016-04-22 2016-05-22 


   user@laptop:~$ `egpg key`

    id: 4A8872C20D6282D1
    uid: Test User <test@example.org>
    fpr: 515B 8C7D 8106 0DC6 E6E8 F28F 4A88 72C2 0D62 82D1 
    trust: ultimate
    cert: 4A8872C20D6282D1 2016-04-22 2016-05-22 
    auth: CEA9603E528CED7D 2016-04-22 2016-05-22 
    sign: 253F0000B8264D90 2016-04-22 2016-05-22 
    encr: A29A4814128F99FF 2016-04-22 2016-05-22 


   user@laptop:~$ `egpg key fpr`

    515B 8C7D 8106 0DC6 E6E8 F28F 4A88 72C2 0D62 82D1


   user@laptop:~$ `egpg key renew 1 year`

    id: 4A8872C20D6282D1
    uid: Test User <test@example.org>
    fpr: 515B 8C7D 8106 0DC6 E6E8 F28F 4A88 72C2 0D62 82D1 
    trust: ultimate
    cert: 4A8872C20D6282D1 2016-04-22 2017-04-22 
    auth: CEA9603E528CED7D 2016-04-22 2017-04-22 
    sign: 253F0000B8264D90 2016-04-22 2017-04-22 
    encr: A29A4814128F99FF 2016-04-22 2017-04-22 


   user@laptop:~$ `echo "This is a test message." > test.txt`

   user@laptop:~$ `egpg seal test.txt`

    You need a passphrase to unlock the secret key for
    user: "Test User <test@example.org>"
    4096-bit RSA key, ID B8264D90, created 2016-04-22 (main key ID 0D6282D1)


   user@laptop:~$ `egpg open test.txt.sealed`

    user: "Test User <test@example.org>"
    4096-bit RSA key, ID 128F99FF, created 2016-04-22 (main key ID 0D6282D1)

    gpg: encrypted with 4096-bit RSA key, ID 128F99FF, created 2016-04-22
          "Test User <test@example.org>"
    gpg: Signature made Fri 22 Apr 2016 10:41:07 AM CEST using RSA key ID B8264D90
    gpg: Good signature from "Test User <test@example.org>"


   user@laptop:~$ `egpg sign test.txt`

    You need a passphrase to unlock the secret key for
    user: "Test User <test@example.org>"
    4096-bit RSA key, ID B8264D90, created 2016-04-22 (main key ID 0D6282D1)


   user@laptop:~$ `egpg verify test.txt.signature`

    gpg: Signature made Fri 22 Apr 2016 10:42:34 AM CEST using RSA key ID B8264D90
    gpg: Good signature from "Test User <test@example.org>"


   user@laptop:~$ `egpg contact search Dashamir`

    gpg: searching for "Dashamir" from hkp server keys.gnupg.net
    (1)	Dashamir Hoxha <dashohoxha@gmail.com>
          2048 bit RSA key C01D2DBD, created: 2015-12-27, expires: 2020-12-31
    (2)	Dashamir Hoxha <dashohoxha@gmail.com>
        keybase.io/dashohoxha <dashohoxha@keybase.io>
          4096 bit RSA key 8D6414F9, created: 2015-05-27, expires: 2017-01-05
    (3)	Dashamir Hoxha <dashohoxha@gmail.com>
        Dashamir Hoxha <d_hoxha@dogana.gov.al>
          2048 bit RSA key 55D59B28, created: 2010-12-12, expires: 2015-12-13 (expired)
    Keys 1-3 of 3 for "Dashamir".  Enter number(s), N)ext, or Q)uit > 1
    gpg: requesting key C01D2DBD from hkp server keys.gnupg.net
    gpg: key C01D2DBD: public key "Dashamir Hoxha <dashohoxha@gmail.com>" imported
    gpg: 3 marginal(s) needed, 1 complete(s) needed, PGP trust model
    gpg: depth: 0  valid:   1  signed:   0  trust: 0-, 0q, 0n, 0m, 0f, 1u
    gpg: next trustdb check due at 2017-04-22
    gpg: Total number processed: 1
    gpg:               imported: 1  (RSA: 1)


   user@laptop:~$ `egpg contact ls`

    id: 4A8872C20D6282D1
    uid: Test User <test@example.org>
    fpr: 515B 8C7D 8106 0DC6 E6E8 F28F 4A88 72C2 0D62 82D1 
    trust: ultimate
    cert: 4A8872C20D6282D1 2016-04-22 2017-04-22 
    auth: CEA9603E528CED7D 2016-04-22 2017-04-22 
    sign: 253F0000B8264D90 2016-04-22 2017-04-22 
    encr: A29A4814128F99FF 2016-04-22 2017-04-22 


    id: 562AC309C01D2DBD
    uid: Dashamir Hoxha <dashohoxha@gmail.com>
    fpr: 1EC0 8B86 1350 EE19 8053 7941 562A C309 C01D 2DBD 
    cert: 562AC309C01D2DBD 2015-12-27 2020-12-31 
    encr: 95B9FAD9DEF9A02A 2015-12-27 2020-12-31 


   user@laptop:~$ `egpg contact certify Dashamir`

   user@laptop:~$ `egpg contact trust Dashamir`

   user@laptop:~$ `egpg contact ls Dashamir`

    id: 562AC309C01D2DBD
    uid: Dashamir Hoxha <dashohoxha@gmail.com>
    fpr: 1EC0 8B86 1350 EE19 8053 7941 562A C309 C01D 2DBD 
    trust: marginal
    cert: 562AC309C01D2DBD 2015-12-27 2020-12-31 
    encr: 95B9FAD9DEF9A02A 2015-12-27 2020-12-31 
    certified by: Test User <test@example.org> (4A8872C20D6282D1)


   user@laptop:~$ `egpg contact rm Dashamir`

    pub  2048R/C01D2DBD 2015-12-27 Dashamir Hoxha <dashohoxha@gmail.com>

    Delete this key from the keyring? (y/N) y


   user@laptop:~$ `egpg key revoke`

    Revocation will make your current key useless. You'll need
    to generate a new one. Are you sure about this? [y/N] y
    gpg: key 0D6282D1: "Test User <test@example.org>" revocation certificate imported
    gpg: Total number processed: 1
    gpg:    new key revocations: 1
    gpg: 3 marginal(s) needed, 1 complete(s) needed, PGP trust model
    gpg: depth: 0  valid:   1  signed:   0  trust: 0-, 0q, 0n, 0m, 0f, 1u
    gpg: next trustdb check due at 2017-04-22


   user@laptop:~$ `egpg key ls`

    No valid key found.

    Try first:  egpg key gen
           or:  egpg key fetch
           or:  egpg key restore
           or:  egpg key recover

   user@laptop:~$ `rm -rf ~/.egpg/`
