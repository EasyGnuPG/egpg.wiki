### Use the default GNUPGHOME:

   testuser@laptop:~$ `egpg default`

    '/home/testuser/.gnupg' -> '/home/testuser/.gnupg-old'
    '/home/testuser/.egpg/.gnupg' -> '/home/testuser/.gnupg'
    OK

   Afterwards `egpg` will use the directory `~/.gnupg` (or whatever is
   in the environment variable $GNUPGHOME) for the key and contacts.
