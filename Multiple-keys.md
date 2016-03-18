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
    # Does ".gpg-agent-info" exist and points to gpg-agent process accepting signals?
    if ! test -f "$EGPG_DIR/.gpg-agent-info" \
    || ! kill -0 $(cut -d: -f 2 "$EGPG_DIR/.gpg-agent-info") 2>/dev/null
    then
        gpg-agent --daemon --no-grab --quiet \
            --options "$EGPG_DIR/.gnupg/gpg-agent.conf" \
            --pinentry-program /usr/bin/pinentry \
            --write-env-file "$EGPG_DIR/.gpg-agent-info" > /dev/null
    fi

    export EGPG_DIR="/home/user/.egpg2"
    # Does ".gpg-agent-info" exist and points to gpg-agent process accepting signals?
    if ! test -f "$EGPG_DIR/.gpg-agent-info" \
    || ! kill -0 $(cut -d: -f 2 "$EGPG_DIR/.gpg-agent-info") 2>/dev/null
    then
        gpg-agent --daemon --no-grab --quiet \
            --options "$EGPG_DIR/.gnupg/gpg-agent.conf" \
            --pinentry-program /usr/bin/pinentry \
            --write-env-file "$EGPG_DIR/.gpg-agent-info" > /dev/null
    fi

    alias egpg1='EGPG_DIR="/home/user/.egpg1" egpg'
    alias egpg1='EGPG_DIR="/home/user/.egpg2" egpg'
    export EGPG_DIR="/home/user/.egpg"

   user@laptop:~$ `source ~/.bashrc`

   user@laptop:~$ `egpg`

    egpg:  EasyGnuPG  v0.7    (hosted at: https://github.com/dashohoxha/egpg) 
    EGPG_DIR="/home/user/.egpg"
    GNUPGHOME="/home/user/.egpg/.gnupg"
    GPG_AGENT_INFO="/tmp/gpg-O9crSx/S.gpg-agent:11361:1"
    GPG_TTY="/dev/pts/4"
    GPG_OPTS=""
    SHARE=
    KEYSERVER=hkp://keys.gnupg.net
    DEBUG=
    1EC0 8B86 1350 EE19 8053 7941 562A C309 C01D 2DBD 

   user@laptop:~$ `egpg1`

    egpg:  EasyGnuPG  v0.7    (hosted at: https://github.com/dashohoxha/egpg) 
    EGPG_DIR="/home/user/.egpg1"
    GNUPGHOME="/home/user/.egpg1/.gnupg"
    GPG_AGENT_INFO="/tmp/gpg-hkVMqs/S.gpg-agent:12523:1"
    GPG_TTY="/dev/pts/4"
    GPG_OPTS=""
    SHARE=
    KEYSERVER=hkp://keys.gnupg.net
    DEBUG=

    No valid key found.

    Try first:  egpg key gen
           or:  egpg key fetch

   user@laptop:~$ `egpg2`

    egpg:  EasyGnuPG  v0.7    (hosted at: https://github.com/dashohoxha/egpg) 
    EGPG_DIR="/home/user/.egpg2"
    GNUPGHOME="/home/user/.egpg2/.gnupg"
    GPG_AGENT_INFO="/tmp/gpg-YQuucs/S.gpg-agent:12525:1"
    GPG_TTY="/dev/pts/4"
    GPG_OPTS=""
    SHARE=
    KEYSERVER=hkp://keys.gnupg.net
    DEBUG=

    No valid key found.

    Try first:  egpg key gen
           or:  egpg key fetch
