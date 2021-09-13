## Mainnet Contract Migration Checklist

Columbus-5 is the latest iteration of the Terra mainnet, which introduces many improvements including the CosmWasm interface. All existing contracts need to be migrated.

1. Update your contract code to be compatible with CosmWasm 0.16 [(Contract Migration)]().
2. Test your updated contracts on LocalTerra or the Bombay testnet [(Integration Tests)](). 
3. Prepare and test the contract migration [(Migration Execution)]():
    - Rehearse contract migration on LocalTerra using an exported genesis.
    - Execute the migration of Tequila contracts on the Bombay network.
4. Test your contracts after executing migration [(Integration Tests)](). 
5. If you have integrations with Anchor, Mirror or Terraswap, go to [this section]() for more information.

## Contract Migration

> Most of the information in this section can also be found in the previously released [Columbus 5 Contract Migration Guide](https://github.com/terra-money/mainnet/wiki/Columbus-5-Contract-Migration-Guide).

As described in the [CosmWasm Medium Post](https://medium.com/cosmwasm/a-path-to-cosmwasm-1-0-13ec59934898), Terra went live with CosmWasm 0.10 in September 2020. CosmWasm has released several versions since then, and the existing contract interface is no longer compatible. With the release of Columbus-5, Terra will adopt the latest interface and use CosmWasm 0.16. All contracts currently deployed must be updated and migrated.

This section describes all the changes that have to be applied to previous version contracts to be compatible with Columbus-5.

### Dependency update

1. Change all dependencies in `Cargo.toml` files to CosmWasm `0.16.0`:

    ```diff
    - cosmwasm-std = { version = "0.10.1" }
    - cosmwasm-storage = { version = "0.10.1" }
    - cosmwasm-schema = { version = "0.10.1" }
    + cosmwasm-std = { version = "0.16.0" }
    + cosmwasm-storage = { version = "0.16.0" }
    + cosmwasm-schema = { version = "0.16.0" }
    ```

1. Check the `iterator` feature default setting. 
    - The `iterator` feature in `cosmwasm-std`, `cosmwasm-vm` and `cosmwasm-storage` is now enabled by default.
    - To disable this feature, specify  `default-features = false`:

    ```diff
    - cosmwasm-std = { version = "0.15.0" }
    + cosmwasm-std = { version = "0.16.0", default-features = false }
    ```

2. Upgrade all other packages to be compatible with `cosmwasm-std` `0.16.0`. 

    Below is a list of the most common packages:

    ```diff
    - cw20 = { version = "0.2" }
    - terra-cosmwasm = { version = "1.2.2" }
    - terraswap = { version = "1.1.0" }
    + cw20 = { version = "0.8" }
    + terra-cosmwasm = { version = "2.2.0" }
    + terraswap = { version = "2.4.0" }
    ```

3. After updating the dependencies, most IDEs will give hints about what code changes are required.

### Build script

1. Update `.cargo/config`

    ```diff
    - unit-test = "test --lib --features backtraces"
    + unit-test = "test --lib"
    ```

2. Update `Cargo.toml`

    ```diff
    - schemars = "0.7"
    + schemars = "0.8.1"
    ```

### Entry points

The following entry points have been redefined:

1. `init`  is now `instantiate`. 
    - Add macro attribute `#[cfg_attr(not(feature = "library"), entry_point)]` to  `init`.
    - `Env` split into `Env` and `MessageInfo`.
    - `InitResponse` and `InitResult`  are deprecated, please use `Response`.

    ```rust
    pub fn init<S: Storage, A: Api, Q: Querier>(
        deps: &mut Extern<S, A, Q>,
        env: Env,
        msg: InitMsg,
    ) -> StdResult<InitResponse> {

    // into 

    #[cfg_attr(not(feature = "library"), entry_point)]
    pub fn instantiate(
        deps: DepsMut,
        env: Env,
        info: MessageInfo,
        msg: InstantiateMsg,
    ) -> StdResult<Response> {
    ```

2. `handle` is now `execute`
    - Add macro attribute `#[cfg_attr(not(feature = "library"), entry_point)]` to `handle`
    - `Env` split into `Env` and `MessageInfo`
    - `HandleResponse` and `HandleResult` are deprecated, please use `Response`

    ```rust
    pub fn handle<S: Storage, A: Api, Q: Querier>(
        deps: &mut Extern<S, A, Q>,
        env: Env,
        msg: HandleMsg,
    ) -> HandleResult {

    // into 

    #[cfg_attr(not(feature = "library"), entry_point)]
    pub fn execute(deps: DepsMut, env: Env, info: MessageInfo, msg: ExecuteMsg) -> StdResult<Response> {
    ```

3. `query` 
    - Add macro attribute `#[cfg_attr(not(feature = "library"), entry_point)]` to `query`.
    - New argument `Env`: contract address and block information on query operations.

    ```rust
    pub fn query<S: Storage, A: Api, Q: Querier>(
        deps: &Extern<S, A, Q>,
        msg: QueryMsg,
    ) -> StdResult<Binary> {

    // into 

    #[cfg_attr(not(feature = "library"), entry_point)]
    pub fn query(deps: Deps, env: Env, msg: QueryMsg) -> StdResult<Binary> {
    ```

5. `migrate`

- Add macro attribute `#[cfg_attr(not(feature = "library"), entry_point)]` to `migrate`.
- `Env` is now split into `Env` and `MessageInfo`.
- `MigrateResponse` and `MigrateResult` are deprecated, please use `Response`.

```rust
pub fn migrate<S: Storage, A: Api, Q: Querier>(
    deps: &mut Extern<S, A, Q>,
    env: Env,
    msg: MigrateMsg,
) -> MigrateResult {

// into 

#[cfg_attr(not(feature = "library"), entry_point)]
pub fn migrate(_deps: DepsMut, env: Env, msg: MigrateMsg) -> StdResult<Response> {
```

### Sub-messages & Reply

Use the sub-messages feature to get response data or events from an executed contract.

- Use the new contract entry point `reply` to get a response after executing a sub-message.

```rust
SubMsg {
    id: 1,
    gas_limit: None,
    msg: WasmMsg::Execute {
        contract_addr: "terra....",
        msg: to_binary(&ExecuteMsg {})?,
        funds: vec![],
    }
    .into(),
    reply_on: ReplyOn::Success,
}
```

- Use the `id` parameter to distinguish between replies.
- Use the `reply_on` parameter to determine the condition to generate a reply callback.

    ```rust
    pub enum ReplyOn {
        /// Always perform a callback after SubMsg is processed
        Always,
        /// Only callback if SubMsg returned an error, no callback on success case
        Error,
        /// Only callback if SubMsg was successful, no callback on error case
        Success,
        /// Never make a callback - this is like the original CosmosMsg semantics
        Never,
    }
    ```

- `reply` can be captured in the reply entry point:

    ```rust
    #[cfg_attr(not(feature = "library"), entry_point)]
    pub fn reply(deps: DepsMut, env: Env, msg: Reply) -> Result<Response, ContractError> {
    ```

- The `Reply` struct contains execution information such as data and attributes.

**Example**:

The following code snippet tries to instantiate the pair contract using a sub-message that will generate a reply "On success:"

- [https://github.com/terraswap/terraswap/blob/7cf47f5e811fe0c4643a7cd09500702c1e7f3a6b/contracts/terraswap_factory/src/contract.rs#L128-L142](https://github.com/terraswap/terraswap/blob/7cf47f5e811fe0c4643a7cd09500702c1e7f3a6b/contracts/terraswap_factory/src/contract.rs#L128-L142)

Once the reply is received, the result can be decoded to get the address of the newly instantiated contract and register it into storage.

- [https://github.com/terraswap/terraswap/blob/7cf47f5e811fe0c4643a7cd09500702c1e7f3a6b/contracts/terraswap_factory/src/contract.rs#L148-L170](https://github.com/terraswap/terraswap/blob/7cf47f5e811fe0c4643a7cd09500702c1e7f3a6b/contracts/terraswap_factory/src/contract.rs#L148-L170)

This is a very powerful feature that enables new mechanisms to be created.

### Response is no longer built using a structure literal

- For better API stability, response is no longer built using a structure literal.
- Instead use `Response::new` as well as relevant [builder-style setters](https://github.com/CosmWasm/cosmwasm/blob/402e3281ff5bc1cd7b4b3e36c2bb9914f07eaaf6/packages/std/src/results/response.rs#L103-L167) to add data:

    ```diff
    -     Ok(Response {
    -         messages: vec![SubMsg::new(send)],
    -         attributes: vec![attr("action", "burn"), attr("payout", msg.payout)],
    -         events: vec![],
    -         data: Some(data_msg.into()),
    -     })
    +     Ok(Response::new()
    +         .add_message(send)
    +         .add_attribute("action", "burn")
    +         .add_attribute("payout", msg.payout)
    +         .set_data(data_msg))
    ```

### Address API changes

- `HumanAddr` is deprecated in favor of  `String`.  `HumanAddr` has no significant safety bonus over `String` and is just a marker type. The new type `Addr` holds validated addresses, created via `Addr::unchecked`, `Api::addr_validate`, `Api::addr_humanize` and JSON deserialization.

> **Warning:** In order to maintain type safety, deserialization into `Addr` must only be done from trusted sources like a contract's state or a query response. User inputs must be deserialized into `String`.

- `deps.api.human_address(&CanonicalAddr)` ⇒ `deps.api.addr_humanize(&str)`
- `deps.api.canonical_address(&HumanAddr)` ⇒ `deps.api.addr_canonicalize(&str)`

### Storage migration

1. Rename the type `Extern` to `Deps` to radically simplify the `init/handle/migrate/query` entrypoints. 
    - Use `DepsMut` instead of `&mut Extern<S, A, Q>`.
    - Use `Deps` instead of `&Extern<S, A, Q>`.
    - You must now use dynamic trait pointers: `foo(api: &dyn Api)` to pass  `foo<A: Api>(api: A)` around.

Here is the quick search-replace guide to fix `contract.rs`:

1. In production (non-test) code:

    ```rust
    <S: Storage, A: Api, Q: Querier> => ``
    &mut Extern<S, A, Q> => DepsMut
    &Extern<S, A, Q> => Deps
    &mut deps.storage => deps.storage where passing into state.rs helpers
    &deps.storage => deps.storage where passing into state.rs helpers
    On the top, remove use cosmwasm_std::{Api, Extern, Querier, Storage}. Add use cosmwasm_std::{Deps, DepsMut}.
    ```

2. In test code only:

    ```rust
    &mut deps, => deps.as_mut(),
    &deps, => deps.as_ref(),
    You may have to add use cosmwasm_std::{Storage} if the compile complains about the trait
    ```

3. If you use cosmwasm-storage, in state.rs:

    ```rust
    <S: Storage> => ``
    <S: ReadonlyStorage> => ``
    <S, => <
    &mut S => &mut dyn Storage
    &S => &dyn Storage
    If you have any references to ReadonlyStorage left after the above, please replace them with Storage
    ```

### Advanced Storage

Singleton and bucket are still available for use. 

For more advanced storage access, use cw-storage-plus with following migration steps:

1. `cowmasm_storage::Singleton` -> `cw_stroage_plus::Item`
    - Remove `read_*` and `store_*` functions.
    - Define `Item` as following (must prepend the length of key):

        ```rust
        pub const CONFIG: Item<Config> = Item::new("\u{0}\u{6}config");

        // store
        CONFIG.save(deps.storage, &config)?;

        // read
        let mut config: Config = CONFIG.load(deps.storage)?;
        ```

2. `cosmwasm_storage::Bucket` -> `cw_storage_plus::Map`
    - Remove `read_*` and `store_*` functions.
    - Define `Map` as follows:

        ```rust
        pub const PAIRS: Map<Addr, PairInfoRaw> = Map::new("pair_info");

        // store
        PAIRS.save(deps.storage, &addr, &pair_info)?;

        // read
        let pair_info: PairInfoRaw = PAIRS.load(deps.storage, &addr)?;
        ```

Checkout [this site](https://github.com/CosmWasm/cw-plus/tree/main/packages/storage-plus) to learn more about different ways of using storage-plus.

### Raw querier migration

The chain now returns raw bytes without json encoding to receive the query response without `from_binary` parsing:

```diff
- let res: Binary = deps.querier.query(&QueryRequest::Wasm(WasmQuery::Raw {
...
- let pair_info: PairInfoRaw = from_binary(&res)?;

// into

+ let pair_info: PairInfoRaw = deps.querier.query(&QueryRequest::Wasm(WasmQuery::Raw {
...
```

### Oracle querier breaking change

> **Warning:** This change is not related to the CosmWasm upgrade but rather to a change in the terra oracle query interface applied in [this issue](https://github.com/terra-money/core/issues/496).

Any contracts using terra oracle exchange rates querier must change their implementation to use reverse exchange rates. The core was reporting exchange rates in reverse `QUOTE/BASE`, but it is fixed to return `BASE/QUOTE`.

Contracts that do not interact with terra oracle exchange rates don't need to take any actions.

### Compiling

 Previously, production builds used the CosmWasm optimizer version `0.10.4`. Please use a `0.16` compatible version such as `0.11.5`: 

```bash
docker run --rm -v "$(pwd)":/code \
	--mount type=volume,source="$(basename "$(pwd)")_cache",target=/code/target \
	--mount type=volume,source=registry_cache,target=/usr/local/cargo/registry \
	cosmwasm/workspace-optimizer:0.11.5
```

### Other resources for contract migration

- CosmWasm Std docs:
[https://docs.rs/cosmwasm-std/0.16.0/cosmwasm_std/](https://docs.rs/cosmwasm-std/0.16.0/cosmwasm_std/)
- CosmWasm sample contracts and packages. Here you can find common used packages like cw20 and storage-plus:
[https://github.com/CosmWasm/cw-plus](https://github.com/CosmWasm/cw-plus)
- A detailed explanation of the changes introduced on each CosmWasm version:

    [https://github.com/CosmWasm/cosmwasm/blob/main/MIGRATING.md](https://github.com/CosmWasm/cosmwasm/blob/main/MIGRATING.md)

- We reccommend using the following  Terraswap contracts as examples:

    [https://github.com/terraswap/terraswap/](https://github.com/terraswap/terraswap/)

## Integration Tests

After updating your contract's code base to be compatible with CosmWasm `0.16`, it is recommended to do several integration tests locally and on testnet to verify that the contracts behave correctly. 

- Use the Columbus-5 compatible LocalTerra to run a simple private chain where you can deploy your contracts and stress test them with unlimited assets while modifying chain parameters.
- Use Bombay to test your contracts in a more realistic public environment. You can also test integrations with other protocols such as Mirror and Anchor.

### LocalTerra

The main branch of LocalTerra repository contains the latest Columbus-5 compatible version. To start it you can follow detailed instructions [here](https://github.com/terra-money/LocalTerra#usage):

```bash
$ git clone --depth 1 https://www.github.com/terra-money/LocalTerra
$ cd LocalTerra

$ docker-compose stop
```

### Bombay testnet

Bombay is the new testnet for Columbus-5. The Bombay network was initialized using an exported genesis from the Columbus-4 Tequila testnet. Previously deployed contracts to Tequila are also present on the Bombay network. Imported contracts will not be operational until the code migration is executed.

Bombay can also be used to deploy and test new contracts. Contract deployment and interaction can be done with terrad (previously terracli), Station, Terra.js (recommended) or other SDKs.

- If you are using Terra.js make sure you are importing the latest Columbus-5 compatible version of Terra.js (2.x).
- To interact with the Bombay network, make sure to use the correct LCD endpoint and chain id:

    ```tsx
    import {
      LCDClient,
    	LocalTerra,
      MnemonicKey,
    	Wallet,
    } from '@terra-money/terra.js';

    const terra = new LCDClient({
      URL: 'https://bombay-lcd.terra.dev',
      chainID: 'bombay-10',
    });
    // .. or 
    const terra = new LocalTerra();

    // then ..
    const wallet = terra.wallet(new MnemonicKey({ mnemonic: '' }));
    const tx = await wallet.createAndSignTx({ .. });
    await terra.tx.broadcast(tx);
    ```

Check out this [handy gist](https://www.notion.so/33d8c9ddb6a9afb2c55edc07c5e07254) for some helpers to:

- Store code
- Instantiate contract
- Execute messages
- Query

 You can test your contracts on Localterra or Bombay by developing your own test scripts or directly integrating your frontends to validate functionalities.

## Migration Execution

All smart contracts on Terra are `wasm` files uploaded to the chain and later instantiated to generate the smart contract. A smart contract is an instance that uses a certain `wasm` file identified by a `code_id`.

- Find what `code_id` each contract uses by querying the contract information:

```bash
$ curl https://lcd.terra.dev/wasm/contracts/terra1wh39swv7nq36pnefnupttm2nr96kz7jjddyt2x
```

When upgrading to Columbus-5 compatible version, rather than migrating the smart contract, we upgrade the wasm file that a certain `code_id` is pointing to. This means that it is not a generic contract migration executed by the owner of the smart contract; instead, it is the code_id creator key (account used when the code was stored), the one that can execute the migration. 

- The code_id creator account can be found querying the code information:

```bash
$ curl https://lcd.terra.dev/wasm/codes/246
```

The creator account will be authorized to execute the code migration by storing a new wasm file, and specifying the code id to migrate:

- type: `wasm/MsgMigrateCode`
- values:
    - `sender` (creator)
    - `code_id`: the code to migrate
    - `wasm_byte_code`: the new updated wasm code

> **Warning:** This operation can only be executed one time for each code id

Execute contract migration with `MsgMigrateCode`.

- For Terrad:

    ```bash
    $ terrad tx wasm store ./{code.wasm} --from {keyname} \ 
      --migrate-code-id {codeID} --chain-id {chainID} \
      --node {nodeURL:26657} --gas-adjustment 1.3 \
      --gas auto --gas-prices 0.456uusd
    ```

- For Terra.js:

    ```tsx
    import {
      LCDClient,
    	LocalTerra,
      MnemonicKey,
    	Wallet,
    } from '@terra-money/terra.js';

    const terra = new LCDClient({
      URL: 'https://bombay-lcd.terra.dev',
      chainID: 'bombay-10',
    });
    // .. or 
    const terra = new LocalTerra();

    // Modify with desired codeID and artifact
    const codeID = 123;
    const newArtifact = 'artifact.wasm';

    // Execute the code migration
    const wallet = terra.wallet(new MnemonicKey({ mnemonic: '' }));
    const migrateCode = new MsgMigrateCode(
    	wallet.key.accAddress,
      codeID,
      fs.readFileSync(newArtifact).toString('base64')
    );

    const tx = await wallet.createAndSignTx({ msgs: [migrateCode] .. });
    await terra.tx.broadcast(tx);
    ```

### Verify contract migration

Contract information will show in finder even if a contract has not been migrated. 

To verify a successful contract migration,  attempt a simple query.

- A successful migration will return a response.
- A failed migration will return an error.

You can also query the code information:

```bash
$ curl https://bombay-lcd.terra.dev/wasm/codes/5202
```

A return of  `code_hash` signals a successful migration:

```json
{
	"height":"5651341",
	"result":{
	  "code_id": "5202",
	  "code_hash": "uHF4L1jt7+c+1O0cd8SC+nRXIxbrcrd3BvRMSvSQx1w=",
	  "creator": "terra18tamrs6p3auq0ldz0h9nylptp7a2v9njpzkfc4"
	}
}
```

### Verify Tequila contract migration on LocalTerra

> **Warning:** Code migration can only be executed once for each code id. It is highly recommended to test migration before doing it on mainnet. 

We provide a tool to export and modify genesis files for bootstrapping a LocalTerra network with the state needed for testing Migration.

1. Find the tool in the  `customize-exported-genesis` branch of `LocalTerra` repository: [https://github.com/terra-money/LocalTerra/tree/customize-exported-genesis](https://github.com/terra-money/LocalTerra/tree/customize-exported-genesis)
2. As explained in the [README](https://github.com/terra-money/LocalTerra/tree/customize-exported-genesis#customize-exported-genesis), a Columbus-5 or Tequila genesis file can be exported with:

    ```bash
    # terrad@v0.4.6
    $ terrad export > exported_genesis.json

    # terrad@v0.5.x
    $ terrad migrate [path-to-genesis] --chain-id=[chain-id] --initial-height=[height] > new_genesis.json
    ```

3.  The tool provides operations to prepare the genesis used on LocalTerra and to migrate wasm code. This feature can be used to migrate Mirror or Anchor contracts without owning the creator keys:

    ```bash
    $ cd genesis-tool
    $ make install

    # Migrate state for localterra
    $ LocalTerra migrate-into-localterra [voting-power] --genesis=[path-to-genesis] --initial-height=[height] > migrated_genesis.json

    # Migrate wasm code
    # Multiple execution allowed
    $ LocalTerra migrate-code [code-id]=[path-to-wasm] [code-id]=[path-to-wasm] ... --genesis [path-to-genesis] > migrated_genesis.json
    ```

4. After generating the modified genesis, move it to the correct folder to be used with LocalTerra:

    ```bash
    $ cp ./migrated_genesis.json ../config/genesis.json 
    $ cp ./migrated_genesis.json ../config_peer/genesis.jso
    ```

**Use Tequila genesis on LocalTerra without further modifications**

If you start LocalTerra on the `customize-exported-genesis` without any additional operation, you will get a LocalTerra network with a previously exported Tequila genesis file. Simply spin up docker-compose:

```bash
$ docker-compose up
```

After having a LocalTerra running with an exported genesis, you can execute the migration and validate that the contracts behave normally.

## Columbus-5 compatible Mirror, Anchor and Terraswap

**Terraswap**

- All Terraswap related `code_ids` have been migrated on `bombay-10`.
- Most token assets on terra use the Terraswap token code id (148 for testnet). All tokens using Terraswap token code id code are also ready and operational on Bombay-10, including mAssets, ANC and MIR.
- You do not need to manage the migration of any  Terraswap code ids for your own tokens or pairs. The code migration will be executed by the Terraswap team and will be operational on the mainnet shortly after Columbus-5 is online.
- Addresses and code ids for Terraswap related contracts will be the same after Columbus-5 migration. [https://docs.terraswap.io/docs/contract_resources/contract_addresses](https://docs.terraswap.io/docs/contract_resources/contract_addresses/)
- The only noticeable change to contract interfaces is the addition of an optional `receiver` parameter on `ProvideLiquidity` message.
- Make sure to use the interfaces and helpers provided in the latest 2.X `terraswap` crate when interacting with Terraswap from other contracts. [https://crates.io/crates/terraswap](https://crates.io/crates/terraswap)
- Token contracts are working with the cw20-legacy contract because of the following differences from the official version of cw20:
    - Balances are stored with  `CanonicalAddr` of the addresses instead of the `Addr`.
    - The `TokenInfo` key for `Raw` queries is `\u{0}\ntoken_info`.

**Mirror**

- All Mirror contracts have been migrated on Bombay-10, so they are operational and available for testing.
- After migration on the testnet and the mainnet, the contract addresses will be the same: [https://docs.mirror.finance/networks](https://docs.mirror.finance/networks)
- Interfaces are unchanged from the previous version.
- Make sure to use interfaces and helpers provided in latest 2.1.X `mirror-protocol` crate when interacting with Mirror from other contracts:
 [https://crates.io/crates/mirror-protocol](https://crates.io/crates/mirror-protocol)

**Anchor**

- All Anchor contracts are on `bombay-10` and `moonshine`. Addresses for the test network can be found here: [https://docs.anchorprotocol.com/smart-contracts/deployed-contracts](https://docs.anchorprotocol.com/smart-contracts/deployed-contracts)
- Contract functionalities and interfaces remain the same.
- The `moneymarket` crate is compatible with the new changes on CosmWasm: [https://crates.io/crates/moneymarket/0.3.0-alpha.1](https://crates.io/crates/moneymarket/0.3.0-alpha.1)

### SDKs

- Terra.js
    - Make sure to use latest `^2.x.x` version
    - Features related to tx querying might malfunction, currently under development
- Mirror.js
    - Interfaces remain the same.
    - Make sure to use `^2.1.x` version.
    - Use with compatible Columbus-5 Terra.js.
- terra-sdk-python
    - Make sure to use latest `^1.x.x` version
    - Some features may be missing, and will be soon
- Anchor.js
    - Interfaces remain the same.
    - Use with the compatible Columbus-5 Terra.js.
    - For now, the alpha version is out:  [`1.2.0-alpha.2`](https://www.npmjs.com/package/@anchor-protocol/anchor.js/v/1.2.0-alpha.2).
- AnchorEarn
    - Interfaces remain the same.
    - Use with the compatible Columbus-5 Terra.js.
    - Make sure to use alpha version `1.1.0-alpha.1`.