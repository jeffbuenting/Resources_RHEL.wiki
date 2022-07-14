# Authentication
## SSH Key-based Authentication
SSH keys are more secure than passwords.  Follow these steps to configure it on the linux server
https://www.digitalocean.com/community/tutorials/how-to-configure-ssh-key-based-authentication-on-a-linux-server
- Generate a key pair
  - Run this on your client
    ```ssh-keygen```
  - select the default location and overwrite if needed.
- copy the public key to your remote server
  ```cat ~/.ssh/id_rsa.pub | ssh username@remote_host "mkdir -p ~/.ssh && cat >> ~/.ssh/authorized_keys"```
  - make sure the new file and folder have the correct permissions https://unix.stackexchange.com/questions/36540/why-am-i-still-getting-a-password-prompt-with-ssh-with-public-key-authentication
    ```chmod -R 750 .ssh```

now you should be able to ssh to the server without using a password.