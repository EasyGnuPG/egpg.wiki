### Get the key and contacts from an existing $GNUPGHOME

   user@laptop:~$ `rm -rf ~/.egpg/`

   user@laptop:~$ `egpg init`

    mkdir: created directory ‘/home/user/.egpg’
    mkdir: created directory ‘/home/user/.egpg/.gnupg’

    Appended the following lines to '/home/user/.bashrc':
    ---------------8<---------------
    ### start egpg config
    export EGPG_DIR="/home/user/.egpg"
    # Does ".gpg-agent-info" exist and points to gpg-agent process accepting signals?
    if ! test -f "$EGPG_DIR/.gpg-agent-info" \
    || ! kill -0 $(cut -d: -f 2 "$EGPG_DIR/.gpg-agent-info") 2>/dev/null
    then
        gpg-agent --daemon --no-grab --quiet \
            --options "$EGPG_DIR/.gnupg/gpg-agent.conf" \
            --pinentry-program /usr/bin/pinentry \
            --write-env-file "$EGPG_DIR/.gpg-agent-info" > /dev/null
    fi
    ### end egpg config
    --------------->8---------------
    Please realod it to enable the new config:
        source /home/user/.bashrc


   user@laptop:~$ `source /home/user/.bashrc`

   user@laptop:~$ `egpg migrate`

    gpg: keyring `/home/user/.egpg/.gnupg/secring.gpg' created
    gpg: keyring `/home/user/.egpg/.gnupg/pubring.gpg' created
    gpg: /home/user/.egpg/.gnupg/trustdb.gpg: trustdb created
    Importing key from: /home/user/.gnupg
    gpg: key C01D2DBD: public key "Dashamir Hoxha <dashohoxha@gmail.com>" imported
    gpg: key C01D2DBD: secret key imported
    gpg: key C01D2DBD: "Dashamir Hoxha <dashohoxha@gmail.com>" not changed
    gpg: Total number processed: 2
    gpg:               imported: 1  (RSA: 1)
    gpg:              unchanged: 1
    gpg:       secret keys read: 1
    gpg:   secret keys imported: 1
    gpg: no ultimately trusted keys found
    Importing contacts from: /home/user/.gnupg
    gpg: key 61309252: public key "Test 1 <test1@example.org>" imported
    gpg: key EC8C9493: public key "Test 2 <test2@example.org>" imported
    gpg: Total number processed: 3
    gpg:               imported: 2  (RSA: 15)
    gpg:              unchanged: 1
    gpg: 3 marginal(s) needed, 1 complete(s) needed, PGP trust model
    gpg: depth: 0  valid:   1  signed:   1  trust: 0-, 0q, 0n, 0m, 0f, 1u
    gpg: depth: 1  valid:   1  signed:   1  trust: 0-, 0q, 0n, 0m, 1f, 0u
    gpg: depth: 2  valid:   1  signed:   0  trust: 1-, 0q, 0n, 0m, 0f, 0u
    gpg: next trustdb check due at 2017-01-05
