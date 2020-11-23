## Instructions

### Fetch upgrade
It uses [core@v0.4.1](https://github.com/terra-project/core/releases/tag/v0.4.1).
```
$ git fetch --all --tags
$ git checkout v0.4.1
```

### Install new binary
```
$ make install
```

### Restart terrad node
```
# If you just run the command
$ terrad start

# If you use systemd
$ sudo systemctl restart terrad
```

### Upgrade Time
Please be ensure do upgrade before below time
```
MAINNET
Fri Jan 01 2021 18:00:00 GMT+0900 (KST)
Fri Jan 01 2021 09:00:00 GMT+0000 (UTC)
Fri Jan 01 2021 01:00:00 GMT-0800 (PST)

TEQUILA
Fri Nov 27 2020 12:00:00 GMT+0900 (KST)
Fri Nov 27 2020 03:00:00 GMT+0000 (UTC)
Thu Nov 26 2020 19:00:00 GMT-0800 (PST)
```
