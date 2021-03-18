## Instructions

### Fetch upgrade
It uses [core@v0.4.5](https://github.com/terra-project/core/releases/tag/v0.4.5).
```
$ git fetch --all --tags
$ git checkout v0.4.5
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
Tue Mar 30 2021 09:00:00 GMT+0000 (UTC)
Tue Mar 30 2021 01:00:00 GMT-0800 (PST)
Tue Mar 30 2021 18:00:00 GMT+0900 (KST)

TEQUILA
Tue Mar 25 2021 09:00:00 GMT+0000 (UTC)
Tue Mar 25 2021 01:00:00 GMT-0800 (PST)
Tue Mar 25 2021 18:00:00 GMT+0900 (KST)
```
