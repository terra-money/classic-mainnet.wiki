## Instructions

### Fetch the latest changes and checkout v0.4.2
The latest version is [core@v0.4.2](https://github.com/terra-project/core/releases/tag/v0.4.2).
```
$ git fetch --all --tags
$ git checkout v0.4.2
```

### Compile the source and install
```
$ make install
```

### Restart terrad node
```
# If you are using the command, make sure to stop the running process
$ terrad start

# If you are using systemd
$ sudo systemctl restart terrad
```

### Upgrade Time
Please be ensure do upgrade before below time
```
MAINNET
Tue Feb 23 2021 02:27:50 GMT+0000 (UTC)
Tue Feb 23 2021 11:27:50 GMT+0900 (KST)
Mon Feb 22 2021 18:27:50 GMT-0800 (PST)
```
