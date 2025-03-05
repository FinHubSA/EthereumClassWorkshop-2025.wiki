In this prac we'll go through the basic concepts of the ERC-721 standard. We'll use the ERC-721 smart contract implementation by the OpenZeppelin library.

# Simple NFT

The smart contract we are testing, YourCollectible.sol is a simple smart contract that implements the [ERC-721](https://eips.ethereum.org/EIPS/eip-721) standard by extending the ERC721 abstract smart contract by OpenZeppelin. It also extends the ERC721Enumerable and ERC721URIStorage.

The enumeration extension is OPTIONAL for ERC-721 smart contracts. This allows your contract to publish its full list of NFTs and make them discoverable. If implemented, a program can find the total supply and get all the NFTs using a for loop. For each user, it's also possible to iterate the tokens they owner using tokenOfOwnerByIndex function which gives the `index`th nft owned by the address passed to the function.

The metadata/storage extension is OPTIONAL for ERC-721 smart contracts. This allows your smart contract to be interrogated for its name and for details about the assets which your NFTs represent. OpenSea the market place for NFTs says:

> Providing asset metadata allows applications like OpenSea to pull in rich data for digital assets and easily display them in-app. Digital assets on a given smart contract are typically represented solely by a unique identifier (e.g., the tokenId in ERC721), so metadata allows these assets to have additional properties, such as a name, description, and image.

The tokenURI function in your ERC721 or the uri function in your ERC1155 contract should return an HTTP or IPFS URL. When queried, this URL should return a JSON blob of data with the metadata for your token [Source: OpenSea](https://docs.opensea.io/docs/metadata-standards).

## Practical

1. We'll fix mintItem method.




