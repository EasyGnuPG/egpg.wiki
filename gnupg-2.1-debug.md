### Debug

   testuser@laptop:~$ `egpg set debug yes`


   testuser@laptop:~$ `egpg sign test.txt`

    debug: /usr/bin/gpg2 --quiet --status-fd=2 --homedir=/dev/shm/egpg.YoWn6SQbmXGk0 --list-secret-keys --with-colons
    debug: /usr/bin/gpg2 --quiet --status-fd=2 --homedir=/dev/shm/egpg.YoWn6SQbmXGk0 --list-keys --with-colons 01965828F3DA198A
    debug: /usr/bin/gpg2 --quiet --status-fd=2 --list-keys --fingerprint --with-sig-check --with-colons 01965828F3DA198A
    debug: /usr/bin/gpg2 --quiet --status-fd=2 --list-keys --with-colons 01965828F3DA198A
    debug: /usr/bin/gpg2 --quiet --status-fd=2 --import /dev/shm/egpg.YoWn6SQbmXGk0/01965828F3DA198A/01965828F3DA198A.pub
    [GNUPG:] IMPORT_OK 0 E8C5C6414838799DD062A2B401965828F3DA198A
    [GNUPG:] IMPORT_RES 1 0 0 0 1 0 0 0 0 0 0 0 0 0 0
    debug: /usr/bin/gpg2 --quiet --no-tty --status-fd=2 --no-tty --batch --command-fd=0 --edit-key 01965828F3DA198A
    [GNUPG:] GET_LINE keyedit.prompt
    [GNUPG:] GOT_IT
    [GNUPG:] GET_LINE edit_ownertrust.value
    [GNUPG:] GOT_IT
    [GNUPG:] GET_BOOL edit_ownertrust.set_ultimate.okay
    [GNUPG:] GOT_IT
    [GNUPG:] GET_LINE keyedit.prompt
    [GNUPG:] GOT_IT
    debug: /usr/bin/gpg2 --quiet --status-fd=2 --local-user 01965828F3DA198A --detach-sign --armor --output test.txt.signature test.txt
    [GNUPG:] BEGIN_SIGNING H8
    [GNUPG:] PINENTRY_LAUNCHED 20338
    Please enter the passphrase to unlock the OpenPGP secret key:
    "Test 1 <test1@example.org>"
    4096-bit RSA key, ID 01965828F3DA198A,
    created 2016-06-06.

    Passphrase: 
    [GNUPG:] SIG_CREATED D 1 8 00 1465233946 E8C5C6414838799DD062A2B401965828F3DA198A


   testuser@laptop:~$ `egpg set debug no`
