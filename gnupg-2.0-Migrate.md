### Get the key and contacts from an existing $GNUPGHOME:

   testuser@laptop:~$ `rm -rf ~/.egpg/`

   testuser@laptop:~$ `egpg init`

    Appended the following lines to '/home/testuser/.bashrc':
    ---------------8<---------------
    ### start egpg config
    export EGPG_DIR="/home/testuser/.egpg"
    #export GNUPGHOME="/home/testuser/.egpg/.gnupg"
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
    Please reload it to enable the new config:
        source "/home/testuser/.bashrc"


   testuser@laptop:~$ `source "/home/testuser/.bashrc"`

   testuser@laptop:~$ `egpg migrate`

    Importing key from: /home/testuser/.gnupg

    Importing contacts from: /home/testuser/.gnupg
