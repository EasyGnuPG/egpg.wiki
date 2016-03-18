   Some basic usage is demonstrated on the examples below.

   user@laptop:~$ `rm -rf ~/.egpg/`

   user@laptop:~$ `egpg`

    No directory '/home/user/.egpg'
    Try first: egpg init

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

   user@laptop:~$ `egpg`

    egpg:  EasyGnuPG  v0.7    (hosted at: https://github.com/dashohoxha/egpg) 
    EGPG_DIR="/home/user/.egpg"
    GNUPGHOME="/home/user/.egpg/.gnupg"
    GPG_AGENT_INFO=""
    GPG_TTY="/dev/pts/8"
    GPG_OPTS=""
    SHARE=
    KEYSERVER=hkp://keys.gnupg.net
    DEBUG=
    gpg: keyring `/home/user/.egpg/.gnupg/secring.gpg' created
    gpg: keyring `/home/user/.egpg/.gnupg/pubring.gpg' created
    gpg: /home/user/.egpg/.gnupg/trustdb.gpg: trustdb created

    No valid key found.

    Try first:  egpg key gen
           or:  egpg key fetch


   user@laptop:~$ `egpg key-gen test@example.org "Test User"`

    Creating a new key.


    Starting haveged which will greatly improve the speed of creating
    a new key, by improving the entropy generation of the system.
    [sudo] password for user: 

    Enter passphrase for the new key: 
    Retype the passphrase of the key: 
    gpg: key 71CF0068 marked as ultimately trusted
    gpg: checking the trustdb
    gpg: 3 marginal(s) needed, 1 complete(s) needed, PGP trust model
    gpg: depth: 0  valid:   1  signed:   0  trust: 0-, 0q, 0n, 0m, 0f, 1u
    gpg: next trustdb check due at 2016-04-16

    Excellent! You created a fresh GPG key. Here's what it looks like:

    id: 969BD1E171CF0068
    uid: Test User <test@example.org>
    fpr: 12FB A098 4EAB 502F D8AC E9D0 969B D1E1 71CF 0068 
    trust: ultimate
    cert: 969BD1E171CF0068 2016-03-17 2016-04-16 
    auth: 7FFAB0D2C6DC09C9 2016-03-17 2016-04-16 
    sign: 839220600A4DEC7D 2016-03-17 2016-04-16 
    encr: B11469C6A9EAE27E 2016-03-17 2016-04-16 

    Creating a revocation certificate.
    Revocation certificate saved at: 
        "/home/user/.egpg/.gnupg/969BD1E171CF0068.revoke"

   user@laptop:~$ `egpg info`

    egpg:  EasyGnuPG  v0.7    (hosted at: https://github.com/dashohoxha/egpg) 
    EGPG_DIR="/home/user/.egpg"
    GNUPGHOME="/home/user/.egpg/.gnupg"
    GPG_AGENT_INFO="/tmp/gpg-hBW4UD/S.gpg-agent:29656:1"
    GPG_TTY="/dev/pts/8"
    GPG_OPTS=""
    SHARE=
    KEYSERVER=hkp://keys.gnupg.net
    DEBUG=
    12FB A098 4EAB 502F D8AC E9D0 969B D1E1 71CF 0068

   user@laptop:~$ `egpg key`

    id: 969BD1E171CF0068
    uid: Test User <test@example.org>
    fpr: 12FB A098 4EAB 502F D8AC E9D0 969B D1E1 71CF 0068 
    trust: ultimate
    cert: 969BD1E171CF0068 2016-03-17 2016-04-16 
    auth: 7FFAB0D2C6DC09C9 2016-03-17 2016-04-16 
    sign: 839220600A4DEC7D 2016-03-17 2016-04-16 
    encr: B11469C6A9EAE27E 2016-03-17 2016-04-16 

   user@laptop:~$ `egpg key fp`

    12FB A098 4EAB 502F D8AC E9D0 969B D1E1 71CF 0068

   user@laptop:~$ `egpg key renew 1y`

    id: 969BD1E171CF0068
    uid: Test User <test@example.org>
    fpr: 12FB A098 4EAB 502F D8AC E9D0 969B D1E1 71CF 0068 
    trust: ultimate
    cert: 969BD1E171CF0068 2016-03-17 2017-03-17 
    auth: 7FFAB0D2C6DC09C9 2016-03-17 2016-04-16 
    sign: 839220600A4DEC7D 2016-03-17 2016-04-16 
    encr: B11469C6A9EAE27E 2016-03-17 2016-04-16 

   user@laptop:~$ `egpg key renew 1y --auth`

    id: 969BD1E171CF0068
    uid: Test User <test@example.org>
    fpr: 12FB A098 4EAB 502F D8AC E9D0 969B D1E1 71CF 0068 
    trust: ultimate
    cert: 969BD1E171CF0068 2016-03-17 2017-03-17 
    auth: 7FFAB0D2C6DC09C9 2016-03-17 2017-03-17 
    sign: 839220600A4DEC7D 2016-03-17 2016-04-16 
    encr: B11469C6A9EAE27E 2016-03-17 2016-04-16 


   user@laptop:~$ `echo "This is a test message." > test.txt`

   user@laptop:~$ `egpg seal test.txt`

    You need a passphrase to unlock the secret key for
    user: "Test User <test@example.org>"
    4096-bit RSA key, ID 0A4DEC7D, created 2016-03-17 (main key ID 71CF0068)

   user@laptop:~$ `egpg open test.txt.sealed`

    user: "Test User <test@example.org>"
    4096-bit RSA key, ID A9EAE27E, created 2016-03-17 (main key ID 71CF0068)

    gpg: encrypted with 4096-bit RSA key, ID A9EAE27E, created 2016-03-17
          "Test User <test@example.org>"
    gpg: Signature made Thu 17 Mar 2016 04:00:59 PM CET using RSA key ID 0A4DEC7D
    gpg: Good signature from "Test User <test@example.org>"

   user@laptop:~$ `egpg sign test.txt`

    You need a passphrase to unlock the secret key for
    user: "Test User <test@example.org>"
    4096-bit RSA key, ID 0A4DEC7D, created 2016-03-17 (main key ID 71CF0068)

   user@laptop:~$ `egpg verify test.txt`

    gpg: Signature made Thu 17 Mar 2016 04:02:42 PM CET using RSA key ID 0A4DEC7D
    gpg: Good signature from "Test User <test@example.org>"

   user@laptop:~$ `egpg key revoke`

    Revocation will make your current key useless. You'll need
    to generate a new one. Are you sure about this? [y/N] y
    gpg: key 71CF0068: "Test User <test@example.org>" revocation certificate imported
    gpg: Total number processed: 1
    gpg:    new key revocations: 1
    gpg: 3 marginal(s) needed, 1 complete(s) needed, PGP trust model
    gpg: depth: 0  valid:   1  signed:   0  trust: 0-, 0q, 0n, 0m, 0f, 1u
    gpg: next trustdb check due at 2017-03-17
    dasho@MacBookPro:~/test$ egpg key ls

    No valid key found.

    Try first:  egpg key gen
           or:  egpg key fetch

   user@laptop:~$ `rm -rf ~/.egpg/`
