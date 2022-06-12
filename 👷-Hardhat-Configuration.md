How this project's Hardhat workspace (`rps-hardhat`) was configured and how to work with it during development.

## Development Dependencies

> All dependencies below added via `$ yarn workspace rps-hardhat add -D <package_name>`

- **`hardhat`**: Adds Hardhat
- **`typescript`**: Adds TypeScript support
- **`chai`**, **`mocha`**, **`@types/node`**, **`@types/mocha`**, **`@types/chai`**: Adds TypeScript-enabled testing support
- **`ts-node`**, **`typechain`**, **`@typechain/ethers-v5`**, **`@typechain/hardhat`**: Adds support to generate contract typings on compile
- **`ethers.js`**, **`@nomiclabs/hardhat-ethers`**, **`hardhat-deploy`**, : Allows using `ethers.js` from anywhere in the workspace
- **`hardhat-deploy-ethers`**: extends the `ethers` object with additional `hardhat-deploy` specific functionality
- **`dotevn`**: add support for referencing environment variables from `.env`

