### Keep the sign/cert private key on a dongle

   testuser@laptop:~$ `egpg key2dongle`

    Enter the dongle directory: /media/user/19BA-88F9/

    '/home/user/.egpg/.gnupg/private-keys-v1.d/C44D9A5C673623B0674F456999EE2607941EC904.key' -> '/media/user/19BA-88F9/.gnupg/C44D9A5C673623B0674F456999EE2607941EC904.key'
    removed '/home/user/.egpg/.gnupg/private-keys-v1.d/C44D9A5C673623B0674F456999EE2607941EC904.key'

    Key moved to /media/user/19BA-88F9/.gnupg/C44D9A5C673623B0674F456999EE2607941EC904.key 

   Afterwards, in order to sign or certify, you need to mount the
   dongle first, otherwise it will not be able to find the
   key. However you can decrypt without the dongle, because the
   decrypting secret key is still on your home directory.

   You can move back the signing private key like this:

   testuser@laptop:~$ `egpg key2dongle --reverse`

    Enter the dongle directory [/media/user/19BA-88F9]: 

    '/media/user/19BA-88F9/.gnupg/C44D9A5C673623B0674F456999EE2607941EC904.key' -> '/home/user/.egpg/.gnupg/private-keys-v1.d/C44D9A5C673623B0674F456999EE2607941EC904.key'
    removed '/media/user/19BA-88F9/.gnupg/C44D9A5C673623B0674F456999EE2607941EC904.key'

    Key moved to /home/user/.egpg/.gnupg/private-keys-v1.d/C44D9A5C673623B0674F456999EE2607941EC904.key 
