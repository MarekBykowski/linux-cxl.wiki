qemu arg
```
-serial pipe:/tmp/guest
```
Take an output from the guest
```
cat /tmp/guest.out
```
Send a command to the guest when login screen appears, send a login string
```
printf "root\n" > /tmp/guest.in
```
Hold qemu
```
ctrl a+c
help
```
