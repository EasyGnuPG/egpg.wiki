### Use more than one private keys:

   EasyGnuPG does not allow more than one valid key (which is
   unexpired and unrevoked). What can you do if you need to use more
   than one private key? You can use different home directories for
   EGPG, one for each key, and they will not mess with each-other.
   Let's see an example of doing this.

   user@laptop:~$ `egpg init ~/.egpg1 <<< n`

   user@laptop:~$ `egpg init ~/.egpg2 <<< n`

   user@laptop:~$ `egpg init ~/.egpg <<< n`

   Now add these lines to `~/.bashrc`:

    export EGPG_DIR="/home/user/.egpg1"
    export EGPG_DIR="/home/user/.egpg2"
    alias egpg1='EGPG_DIR="/home/user/.egpg1" egpg'
    alias egpg2='EGPG_DIR="/home/user/.egpg2" egpg'
    export EGPG_DIR="/home/user/.egpg"


   user@laptop:~$ `source ~/.bashrc`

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


   user@laptop:~$ `egpg1`

    EasyGnuPG 2.1-0.9    ( https://github.com/dashohoxha/egpg )

    EGPG_DIR="/home/user/.egpg1"
    GNUPGHOME="/home/user/.egpg1/.gnupg"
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


   user@laptop:~$ `egpg2`

    EasyGnuPG 2.1-0.9    ( https://github.com/dashohoxha/egpg )

    EGPG_DIR="/home/user/.egpg2"
    GNUPGHOME="/home/user/.egpg2/.gnupg"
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
