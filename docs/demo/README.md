# AiTokeniartverse — historical demonstration

These are original screenshots supplied from a March 2024 project demonstration. They are historical evidence, not screenshots captured from the current cleaned repository. The broader AiTokeniartverse application included a document-tokenization interface; that module is not included in the current `ai-nft-generator` source tree.

## 1. Connect the wallet

![Original artwork interface with wallet connect control](wallet-connect.png)

The original interface presents a wallet connection and fields for an artwork name and description.

## 2. Review the mint request

![MetaMask confirmation on the local Hardhat development network](hardhat-mint-request.png)

The demonstration shows a MetaMask transaction request on Hardhat. The displayed ETH amount and currency estimate are from the development-network interface, not evidence of a real-money payment or a mainnet deployment.

## 3. Generated artwork

![Generated pixel-art forest with animals](generated-artwork.png)

The interface displays artwork for the prompt “Create a forest with animals” and a success message. This screen alone does not establish a confirmed mint on a public blockchain.

## Scope and reproducibility

The archived React code calls a Stable Diffusion image-generation endpoint, prepares metadata through NFT.Storage/IPFS and requests an ERC-721 mint through ethers.js. The screenshots do not prove that the historical services remain available. Current automated checks are static checks, not end-to-end execution. No live wallet, paid service or real API credentials are required to review this documentation.

Screenshots are retained as supplied, including the original recording controls. They are not a security audit or proof of ownership of third-party artwork or source code. Existing attribution and licensing notices remain applicable.
