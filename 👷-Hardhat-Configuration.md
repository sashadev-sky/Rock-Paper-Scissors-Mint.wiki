# rps-hardhat

This wiki provides details on configuring Rock-Paper-Scissors-Mint's Hardhat workspace, **rps-hardhat**. It assumes you have [initialized the Yarn package and Hardhat project](https://github.com/sashadev-sky/Rock-Paper-Scissors-Mint/wiki/%F0%9F%A7%B6-Yarn-Configuration#workspaces-packages) already.

## Development Dependencies

### Adding development dependencies

> To add the below dependencies, run
> ```bash
> $ yarn workspace rps-hardhat add -D <package_name>
> ```

### Package Overview

- **TypeScript**: Add TypeScript support
  - **`typescript`**
- **Testing**: Add TypeScript-enabled testing support
  - **`chai`**
  - **`mocha`**
  - **`@types/node`**
  - **`@types/mocha`**
  - **`@types/chai`**
  - **`ethereum-waffle@4.0.0-alpha.8`**
  - **`@nomiclabs/hardhat-waffle`** - Hardhat integration with **Waffle** to build smart contract tests (taking advantage of both this and `ethereum-waffle`)
- **Typings**: Add support to generate contract typings on compile
  - **`ts-node`**
  - **`typechain`**
  - **`@typechain/ethers-v5`**
  - **`@typechain/hardhat`**
- **Ethereum Blockchain and Ecosystem Interactions**: Add support for blockchain interactions via `ethers.js` from anywhere in the workspace
  - **`alchemy-sdk`**
  - **`ethers.js`**,
  - **`@nomiclabs/hardhat-ethers`**,
  - **`hardhat-deploy`**
  - **`hardhat-deploy-ethers`**: extends the `ethers` object with additional `hardhat-deploy` specific functionality
- **Smart Contract Development**: OpenZeppelin Upgradable Contracts support
  - **`@openzeppelin/contracts-upgradeable`**
  - **`@openzeppelin/hardhat-upgrades`**
- **Smart Contract Verification**: Add support for verification with Etherscan if not deployed locally
  - **`@nomiclabs/hardhat-etherscan`**
- **General Development**
  - **`dotenv`**: Support for referencing environment variables from `.env`

## Configuration

A `tsconfig.json` will be setup for you already, as well as a starter `hardhat.config.ts`.

### `.env.example`

```shell
# Required for deploying contracts to specific networks
ALCHEMY_TESTNET_KEY=
ALCHEMY_MAINNET_KEY=
# Required for verifying code after deployment
ETHERSCAN_TESTNET_KEY=
ETHERSCAN_MAINNET_KEY=
MNEMONIC=
```

### `hardhat.config.ts`

This project's final `hardhat.config.ts`, annotated for clarity:

```ts
import { config as dotenvConfig } from 'dotenv';
dotenvConfig();

// there's no need to import @nomiclabs/hardhat-ethers as @nomiclabs/hardhat-waffle already does it.
import '@nomiclabs/hardhat-waffle';
import '@nomiclabs/hardhat-etherscan';
import '@openzeppelin/hardhat-upgrades';
import { HardhatUserConfig, task } from 'hardhat/config';
import 'hardhat-deploy';
import 'hardhat-deploy-ethers';
import '@typechain/hardhat';
import '@typechain/ethers-v5';

import { Network } from 'alchemy-sdk';

const config: HardhatUserConfig = {
  solidity: {
    version: '0.8.19', // must match the solidity version you use in your contract
      settings: {
        optimizer: {
          // prevent ProviderError: max code size exceeded
          enabled: true,
          runs: 1,
        },
      },
    },
    namedAccounts: {
      deployer: 0, // Setup the deployer account. By default it will take the first account as deployer
    },
    networks: { // supported networks
      localhost: {
        url: 'http://localhost:8545',
        // If there is no mnemonic, it will just use account 0 of the Hardhat node to deploy
        // accounts: {
        //   mnemonic: process.env.MNEMONIC,
        // },
      },
      goerli: {
        url: `https://${Network.ETH_GOERLI}.g.alchemy.com/v2/${process.env.ALCHEMY_TESTNET_KEY}`,
        accounts: {
          mnemonic: process.env.MNEMONIC
        },
      },
      mainnet: {
        url: `https://${Network.ETH_MAINNET}.g.alchemy.com/v2/${process.env.ALCHEMY_MAINNET_KEY}`,
        accounts: {
          mnemonic: process.env.MNEMONIC,
        },
      },
    },
    /**
     * Update the default path of the `generated` folder created from a Hardhat deployment to a path in the frontend so that it
     * can access the ABI of the deployed contract
     **/
    paths: {
      cache: '../frontend/src/generated/cache',
      artifacts: '../frontend/src/generated/artifacts',
    },
    etherscan: { // Provided by the `@nomiclabs/hardhat-etherscan` plugin
      apiKey: {
        goerli: process.env.ETHERSCAN_TESTNET_KEY || '',
        mainnet: process.env.ETHERSCAN_MAINNET_KEY || '',
      },
    },
  },
};

export default config;
```
