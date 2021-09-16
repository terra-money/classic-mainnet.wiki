# Migration Guide

Columbus-5 upgrade is designed to support almost all legacy interface for legacy services, but there are inevitable core changes due to breaking changes from CosmosSDK and CosmWasm.

* [CosmosSDK migration guide](https://docs.cosmos.network/master/migrations/rest.html)
* [CosmWasm migration guide](https://github.com/terra-money/mainnet/wiki/Columbus-5-Contract-Migration-Guide)

## Breaking Changes V2
Cosmos Team found vulnerability in legacy tx support, so they removed legacy `[POST] /txs` endpoints from [v0.44.0](https://github.com/cosmos/cosmos-sdk/releases/tag/v0.44.0).

To avoid sudden big changes, Terra introduces custom endpoint `[POST] /txs` endpiont which internally converts the legacy tx to a new proto style tx with some additional inputs and broadcasts converted txs. [details](https://github.com/terra-money/core/pull/551)

> This new feature is applied in terra.js@v2.0.6.
```js
{
  "tx": StdTx,
  "mode": "block" | "sync" | "async",
   // Below fields are newly introduced optional arguments.
   // To convert legacy tx to new proto tx, we need each signer's sequence number. 
   // If this field is not given, we fetch the sequence from the chain state. Normal 
   // users can skip this field as well, but the users who are sending tx faster than 
   // block time need to provide this field.
  "sequences": ["1", "2"],
  "fee_granter": "",
  "timeout_height": "10"
}
```

### Offline TxHash Generation
You have to keep in mind that the generated txbytes will be different from the legacy one, 
which means **Generated TxHash** will be different from `hash(sha256sum(legacyTxBytes))`.

To generate a proper txhash in offline, you need to use proto encoding for a new proto txbytes.

We are keeping the **proto** libraries in https://github.com/terra-money/terra.proto, so 
you can use this libraries or please left issue for new language support.


### Terra.js

* v2.0.6 - still support legacy endpoint `/txs` with other legacy query endpoints.
* v2.1.0 - support new style endpoints with whole proto support

## Breaking Changes on Tx Generation

If you are using terra.js, you just need to bump the version to bombay tag `$ npm i @terra-money/terra.js`.

Normal wallet developers only need to fix these two updates.

#### */auth/accounts/{address}*

`coins` field removed from the response, you can use one of following endpoints to get `coins`
* `/bank/balances/{address}` 
* `/cosmos/bank/v1beta1/balances/{address}`
* `/cosmos/bank/v1beta1/balances/{address}/{denom}`

#### */txs/estimate_fee*

Request format changed to receive `BaseReq` with `msgs`
```
{
   "base_req":{
      "from":"terra1wg2mlrxdmnnkkykgqg4znky86nyrtc45q336yv",
      "memo":"Sent via Terra Station 🚀",
      "chain_id":"columbus-3",
      "account_number":"0",
      "sequence":"1",
      "gas":"200000",
      "gas_adjustment":"1.2",
      "fees":[
         {
            "denom":"uluna",
            "amount":"50"
         }
      ],
      "simulate":false
   },
   "msgs":[
      {
         "type":"bank/MsgSend",
         "value":{
            "from_address":"terra1wg2mlrxdmnnkkykgqg4znky86nyrtc45q336yv",
            "to_address":"terra14u47f8ufn2agqlpdpnfvcd2782zgnus9nslmfc",
            "amount":[
               {
                  "denom":"ukrw",
                  "amount":"10000000"
               }
            ]
         }
      }
   ]
}
```

Response format also changed to return `StdFee`
```
{
  "fee": {
    "gas": "string",
    "amount": [
      {
        "denom": "uluna",
        "amount": "50"
      }
    ]
  }
}
```

If you want to migrate the interface to new Protobuf style endpoint, you can refer https://bombay-lcd.terra.dev/swagger/
* `/cosmos/tx/v1beta1/simulate` 
* `/terra/tx/v1beta1/compute_tax`


## Breaking Changes on Deposit Check

### Transfer Event Format
`coin_received` & `coin_spent` events are added. 
The value of `message.action` has been changed to use protobuf namespace. (e.g. formal send becomes /cosmos.bank.v1beta1.MsgSend)

```
{
...
"logs": [
   {
      "events":[
         {
            "type":"coin_received",
            "attributes":[
               {
                  "key":"receiver",
                  "value":"terra1gtudrw3vpxhdt2vd8jy6gz393gdwcfuql8pugl"
               },
               {
                  "key":"amount",
                  "value":"1000000000uluna"
               }
            ]
         },
         {
            "type":"coin_spent",
            "attributes":[
               {
                  "key":"spender",
                  "value":"terra1h8ljdmae7lx05kjj79c9ekscwsyjd3yr8wyvdn"
               },
               {
                  "key":"amount",
                  "value":"1000000000uluna"
               }
            ]
         },
         {
            "type":"message",
            "attributes":[
               {
                  "key":"action",
                  "value":"/cosmos.bank.v1beta1.MsgSend"
               },
               {
                  "key":"sender",
                  "value":"terra1h8ljdmae7lx05kjj79c9ekscwsyjd3yr8wyvdn"
               },
               {
                  "key":"module",
                  "value":"bank"
               }
            ]
         },
         {
            "type":"transfer",
            "attributes":[
               {
                  "key":"recipient",
                  "value":"terra1gtudrw3vpxhdt2vd8jy6gz393gdwcfuql8pugl"
               },
               {
                  "key":"sender",
                  "value":"terra1h8ljdmae7lx05kjj79c9ekscwsyjd3yr8wyvdn"
               },
               {
                  "key":"amount",
                  "value":"1000000000uluna"
               }
            ]
         }
      ]
   }
]
...
}
```




