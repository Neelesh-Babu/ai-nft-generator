# AI NFT Generator — React and Solidity Prototype

A supplied tutorial-style prototype combining a React frontend, a Hugging Face image-generation API, NFT.Storage/IPFS references and a Solidity ERC-721 contract using Hardhat and OpenZeppelin.

## Review status

See `ORIGINAL-SETUP.md` for the supplied installation and local Hardhat instructions. Dependencies, API availability, contract behavior and the frontend were not executed here. The original setup expects client-side React environment variables; **do not enter real API tokens into this frontend or deploy it publicly**. A secure backend and current service/API compatibility review are necessary before live use. No real blockchain deployment or transaction is required for review.

## Attribution and scope

The supplied Solidity contract explicitly declares `UNLICENSED`; no repository-wide redistribution permission or original contribution has been established. Obtain the relevant permission or establish your ownership before uploading any code, including to a private GitHub repository. The original setup and code notices are retained. This is not presented as an independently developed or production-ready system.

## Architecture

`src/` contains the React interface and API integration, `contracts/NFT.sol` defines the ERC-721 minting contract, and `scripts/` and `test/` contain the original deployment and contract-test code. The supplied network configuration targets local Hardhat.

## Validation

Run `python tools/check_project.py` for JSON, file-presence and empty-example-credential checks. Dependency resolution, smart-contract compilation and tests are intentionally not run in this batch; no token, wallet, live API or deployment is needed. A production system would need a secure server-side credential boundary and dependency review.

<!-- aitokeniartverse-historical-demo -->
## AiTokeniartverse — historical project demonstration (2024)

The original AiTokeniartverse artwork interface demonstrated text-prompt image generation and a local Hardhat mint-request workflow. The screenshots below are historical recordings, not a fresh execution of this repository.

![Original AiTokeniartverse artwork demonstration](docs/demo/generated-artwork.png)

[View the original wallet, mint-request and artwork walkthrough](docs/demo/README.md).

The broader historical platform also included document tokenization; that Ethereum document module is not included in this repository. Existing source attribution and licensing notices apply. Current checks do not establish end-to-end execution or mainnet deployment.

<!-- aitokeniartverse-phase-relationship -->
## AiTokeniartverse — Phase 1 and related work

This repository represents Phase 1: AI-generated artwork and NFT creation. [Phase 2: Blockchain File Storage](https://github.com/Neelesh-Babu/blockchain-file-storage) is maintained separately and includes the historical document-upload demonstration alongside the Python blockchain core. Neither repository alone contains the entire original platform.
