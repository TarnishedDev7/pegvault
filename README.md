# PegVault

A decentralized stablecoin protocol written in Solidity. Deposit WETH or WBTC as collateral and mint DSC, a token designed to stay at 1 US dollar.

> Learning project. It hasn't been audited, so don't use it with real funds.

## How it works

- **Overcollateralized:** every $1 of DSC needs at least $2 of collateral behind it.
- **Health factor:** if a position falls below 1, it can be liquidated.
- **Liquidation:** anyone can repay an unhealthy position's debt and receive its collateral plus a 10% bonus.
- **Prices:** come from Chainlink feeds. If a price is more than 3 hours old, the protocol stops using it and reverts.

## Run it

You need [Foundry](https://getfoundry.sh).

```shell
git clone --recurse-submodules https://github.com/TarnishedDev7/pegvault.git
cd pegvault
cp .env.example .env
forge build
forge test
```

The suite has unit tests and invariant tests. The main invariant checks that the collateral is always worth at least as much as the DSC supply.

## Deploy to a local chain

Start `anvil` in one terminal, then run this in another:

```shell
source .env
forge script script/DeployDSC.s.sol --rpc-url $ANVIL_RPC_URL --private-key $DEFAULT_ANVIL_KEY --broadcast
```

## Layout

```text
src/DSCEngine.sol                 collateral, minting and liquidation
src/DecentralizedStableCoin.sol   the DSC token
src/Libraries/OracleLib.sol       stale price check
script/                           deployment
test/                             unit and invariant tests
```

## Credits

Based on the stablecoin project from Patrick Collins' Foundry course at [Cyfrin Updraft](https://updraft.cyfrin.io).
