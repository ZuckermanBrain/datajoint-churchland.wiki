You can ssh onto the U19 server without needing to enter a password by using macOS keychain. This will be particularly helpful for remote development. To configure password-less login, follow the instructions below, being sure to replace YOUR_UNI with your Columbia uni where indicated.

### 1. Generate an rsa key pair
We'll use 4096-bit encryption and will call our key "u19_rsa", but you can change the name if desired. Launch the console and enter
```console
[local]$ ssh-keygen -t rsa -b 4096 -f ~/.ssh/u19_rsa
```
It will prompt you to set a passphrase.

### 2. Add the private key to macOS keychain
Next, we'll add the private key you just created (containing your passphrase) to the macOS keychain. Enter
```console
[local]$ ssh-add -K ~/.ssh/u19_rsa
```

### 3. Copy the public key to the remote server
For this step you will need to check your home directory on the remote server (ssh and provide your password as normal). If you DO NOT have a .ssh folder in your home directory on the remote server and a file called “authorized_keys” within, then enter in the locally running terminal
```console
[local]$ cat ~/.ssh/u19_rsa.pub | ssh <YOUR_UNI>@datajoint-dev.u19motor.zi.columbia.edu “mkdir ~/.ssh; cat >> ~/.ssh/authorized_keys”
```
_Otherwise_, enter
```console
[local]$ cat ~/.ssh/u19_rsa.pub | ssh <YOUR_UNI>@datajoint-dev.u19motor.zi.columbia.edu “cat >> ~/.ssh/authorized_keys”
```

### 4. Configure the permissions for .ssh and authorized_keys on the server
Enter
```console
[local]$ ssh <YOUR_UNI>@datajoint-dev.u19motor.zi.columbia.edu
[server]$ chmod 700 ~/.ssh
[server]$ chmod 600 ~/.ssh/authorized_keys
```

### 5. Add the custom key to the ssh client
Return to local and enter
```console
[local]$ eval `ssh-agent`
[local]$ ssh-add ~/.ssh/u19_rsa
```

_Optional_: Check that it worked. If so, the following commands should produce the same output:
```console
[local]$ ssh-add -l
[local]$ ssh-keygen -l -f ~/.ssh/u19_rsa.pub
```

### 6. Configure OS X to read your key passphrase from the keychain
Open the file “config” in your local ~/.ssh directory and add the following lines:
```
Host datajoint-dev.u19motor.zi.columbia.edu
  Hostname datajoint-dev.u19motor.zi.columbia.edu
  User <YOUR_UNI>
  AddKeysToAgent yes
  UseKeychain yes
  IdentityFile ~/.ssh/u19_rsa
```

### 7. Test the configuration
You should now be able to ssh onto the server without entering a password. Try
```console
[local] ssh <YOUR_UNI>@datajoint-dev.u19motor.zi.columbia.edu
```
to ensure that it worked. The configuration lines in the previous step can be duplicated in the config file and the host addresses updated on the first and second lines to configure logins to the other U19 nodes.