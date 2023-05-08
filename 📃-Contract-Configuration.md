# How to Create and Deploy an ERC1155 NFT

## Create a Contract

Head over to the [OpenZeppelin Contracts Wizard](https://wizard.openzeppelin.com/) and fill out the generator for ERC1155. (See **Configuration** in [OpenZeppelin `ERC1155` Notes](https://github.com/sashadev-sky/Rock-Paper-Scissors-Mint/blob/main/docs/oz_erc1155.md))

### Interact with a Contract

Open the contract in the [Remix](https://remix.ethereum.org/) IDE to interact with it.

### Compatibility with OpenSea

When hitting `uri` you will get a uri in the same format as the output shown below:

![Unsupported uri output](https://github.com/sashadev-sky/Rock-Paper-Scissors-Mint/blob/main/docs/images/ipfs-non-compatible-uri.png)

**OpenSea does not support the returned URI format, so we will need to overwrite the `uri` function to return it in the correct format.**

1. Import `StringsUpgradeable.sol`, an OpenZeppelin contract to convert `Integer` to `String`.

2. Override the `uri` function with a custom one which converts the passed token id from an integer to a string and returns the complete URI.

<br>

   ```solidity
   // contracts/RPS.sol
   import "@openzeppelin/contracts-upgradeable/utils/StringsUpgradeable.sol";
   //...
   function uri(uint256 _tokenid) override public pure returns (string memory) {
       return string(
            abi.encodePacked(
                "https://ipfs.io/ipfs/bafybeicxlrrqm5l6uqtngfmdgrzzqrklu2vdqwg3dx32fcqpffh7qyryju/",
                StringsUpgradeable.toString(_tokenid),".json"
            )
        );
    }
   ```

3. Compile and Deploy

4. Hit `uri` again and see the difference:

![Supported uri output](https://github.com/sashadev-sky/Rock-Paper-Scissors-Mint/blob/main/docs/images/ipfs-compatible-uri.png)