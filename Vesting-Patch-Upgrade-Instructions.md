With support from our lead investors from pre-seed and seed rounds that make up over 85% of invested capital, we've implemented a vesting rule change that will drastically reduce price uncertainty.

https://github.com/terra-project/core/issues/180

**If you are running a node on `Columbus-2`, you MUST follow the below instructions to upgrade your `terrad` prior to block 230000 (approximately Sun Jun 23 2019 00:50:00 GMT+0000 (UTC))**.

1. Update Terra Core to release v0.2.2
```$ git fetch --all
$ git checkout v0.2.2
$ git pull origin v0.2.2
$ make
```

Expected `terrad` version output 
```
terrad version --long
core: 0.2.2
git commit: 4893ffa8f7be1645c550dab3c64ac634d0855e95
go.sum hash: 
build tags: netgo ledger
go version go1.12.1 darwin/amd64
```

2. Restart terrad
```
$ pkill {terrad process}
$ terrad start
```

And that's it! 