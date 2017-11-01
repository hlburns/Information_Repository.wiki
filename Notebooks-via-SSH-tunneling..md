# SSH Tunnelling #

## RSA Keys ##

Life is a lot easier without passwords, allows for a lot more automation.
To set up RSA keys:

1. Generate Keys

`ssh-keygen -t rsa`

You will need to enter the file location to store the key and passphrase is required.

2. Copy the key to server

`ssh-copy-id user@ip.address`

The key should now appear in ~/.ssh/authorized_keys on the server.

you should now be able to log in without entering a password.

## Config files and forwarding ##