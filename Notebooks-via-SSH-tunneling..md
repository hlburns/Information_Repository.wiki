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
Then edit your .ssh/config file . E.g. for thalassa using vpn. With out vpn you need an extra line to route through the gateway machine

```bash
Host thalassa
User $USER
ForwardAgent yes
ForwardX11 yes
Hostname thalassa.noc.soton.ac.uk
IdentityFile ~/.ssh/id_rsa_thalassa
ServerAliveInterval 240
```

With forwarding:

```bash
User $USER
ForwardAgent yes
ForwardX11 yes
Hostname theia.noc.soton.ac.uk
IdentityFile ~/.ssh/id_rsa_theia
ServerAliveInterval 240
```

## Launching the Notebook ##

Make sure the config file is set up to run on localhost and set up for your port of choice e.g. 9999

## Tunneling ##

Now that the notebook is running on your local machine set up the tunnel:

`ssh -N -f -L localhost:9999:localhost:9999 $USER@theia`

Now you can access the notebook at localhost:9999 in your browser.

## Links ##
[Notebooks via tunneling](https://coderwall.com/p/ohk6cg/remote-access-to-ipython-notebooks-via-ssh)

[SSH KEYS](https://www.digitalocean.com/community/tutorials/how-to-set-up-ssh-keys--2)