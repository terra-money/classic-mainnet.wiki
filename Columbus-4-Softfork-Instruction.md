# Columbus-4 Softfork Instruction

## Fetch upgrade
```
$ git fetch --all --tags
$ git checkout v0.4.1
```

## Install new binary
```
$ make install
```

## Restart terrad node
```
# If you just run the command
$ terrad start

# If you use systemd
$ sudo systemctl restart terrad
```