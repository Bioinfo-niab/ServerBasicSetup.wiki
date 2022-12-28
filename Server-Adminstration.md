## User account commands

``` 
$ sudo adduser sandeep

Type your own password and other info:

```

## Account Detail Verification
```
$ cat /etc/passwd
$ grep '^sandeep' /etc/passwd

```
## by using the useradd command on Ubuntu:
```
$ sudo useradd -s /bin/bash -d /home/sandeep/ -m -G sudo sandeep
$ sudo passwd sandeep

-s /bin/bash – Set /bin/bash as the login shell of the new account
-d /home/sandeep/ – Set /home/sandeep/ as the home directory of the new Ubuntu account
-m – Create the user’s home directory
-G sudo – Make sure sandeep user can sudo i.e. give admin access to the new account


```

## To change password
```
sudo passwd {username}
$ sudo passwd sandeep
```

## check user password expiration using chage

```
$ chage -l sandeep

```

## Set user account expiry

```
$ sudo chage -E EXPIRE_DATE userName
$ sudo chage -E 2020-03-31 sandeep

```

## Set Password expiry

```
$ sudo chage -W WARN_DAYS userName
$ sudo chage -W 30 raj

# check after setting warning date
$ chage -l sandeep

```
