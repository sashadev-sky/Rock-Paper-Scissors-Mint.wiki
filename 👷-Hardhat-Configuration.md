How this project's Hardhat workspace (`rps-hardhat`) was configured and how to work with it during development.

## Initialize Hardhat

After adding the `hardhat` development dependency, a TypeScript-enabled Hardhat project can be initialized with the `$ yarn hardhat` command. Select the TypeScript option from the dropdown but install the necessary dependencies manually.

## Development Dependencies

> All dependencies below added via `$ yarn workspace rps-hardhat add -D <package_name>`

- **`typescript`**: Adds TypeScript support
- **`chai`**, **`mocha`**, **`@types/node`**, **`@types/mocha`**, **`@types/chai`**: Adds TypeScript-enabled testing support
- **`ts-node`**, **`typechain`**, **`@typechain/ethers-v5`**, **`@typechain/hardhat`**: Adds support to generate contract typings on compile
- **`ethers.js`**, **`@nomiclabs/hardhat-ethers`**, **`hardhat-deploy`**, : Allows using `ethers.js` from anywhere in the workspace
- **`hardhat-deploy-ethers`**: extends the `ethers` object with additional `hardhat-deploy` specific functionality
- **`@nomiclabs/hardhat-waffle`**, **`ethereum-waffle@4.0.0-alpha.8`**: Hardhat integration with **Waffle** to build smart contract tests, taking advantage of both
- **`@openzeppelin/hardhat-upgrades`**: OpenZeppelin Upgradable Contracts support
- **`dotevn`**: add support for referencing environment variables from `.env`

## Configuration

A `tsconfig.json` will be setup for you already, as well as a starter `hardhat.config.ts`

This project's setup, annotated for clarity:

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

const config: HardhatUserConfig = {
  solidity: {
    version: '0.8.10', // must match the solidity version you use in your contract
      settings: {
        optimizer: {
          // prevent ProviderError: max code size exceeded
          enabled: true,
          runs: 1,
        },
      },
    },
    namedAccounts: {
      deployer: 0,
    },
    networks: { // supported networks
      localhost: {
        url: 'http://localhost:8545',
        /**
         * if there is no mnemonic, it will just use account 0 of the hardhat node to deploy
         * (you can put in a mnemonic here to set the deployer locally like so:
         *
         *     accounts: {
         *       mnemonic: process.env.MNEMONIC,
         *    },
         * )
         **/
      },
      rinkeby: {
        url: `https://eth-rinkeby.alchemyapi.io/v2/${process.env.ALCHEMY_STAGING_KEY}`,
        accounts: { mnemonic: process.env.MNEMONIC },
      },
      mainnet: {
        url: `https://eth-mainnet.alchemyapi.io/v2/${process.env.ALCHEMY_PRODUCTION_KEY}`,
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
    etherscan: {
      apiKey: {
        rinkeby: process.env.ETHERSCAN_STAGING_KEY || '6EAGC2DEG6PP3M1GP1I86QJPQAUE4ESW1W',
        mainnet: process.env.ETHERSCAN_PRODUCTION_KEY || '6EAGC2DEG6PP3M1GP1I86QJPQAUE4ESW1W',
      },
    },
  },
};

export default config;
```

Compile contracts and generate Typechain Typings

```bash
$ yarn compile
```



