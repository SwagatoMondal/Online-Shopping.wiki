As you already setup password free login to your remote, you can now revoke root login and password entry to your remote machine.
```
<username>@<hostname>:~$ sudo nano /etc/ssh/sshd_config
[sudo] password for <username>:
```
Your file in open now in edit mode.

## Revoke root login
To revoke root login scroll to this line -
```
PermitRootLogin yes
```
Make sure this line is uncommented, and change the value from `yes` to `no`.

## Revoke password authentication
To revoke password authentication access, scroll to this line -
```
#PasswordAuthentication yes
```
Uncomment the line and set the value to `no` -
```
PasswordAuthentication no
```

Now you can save and exit the file.

## Restart the SSH service
Now restart your SSH service, by running the following command -
```
sudo systemctl restart sshd
```