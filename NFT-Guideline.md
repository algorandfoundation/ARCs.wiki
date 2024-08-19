# NFT Guideline
## 1: Immutable NFT : ARC-3
Immutable NFTs are digital assets that cannot be altered or modified once created. ARC-3 ensures that the data and information of the asset cannot be changed.
Characteristics:
- MetaData off-chain (Any URL can be used, mostly IPFS.)

## 2: Mutable NFTs : ARC-3/ARC-19
Mutable URLs allow creators to modify the link's destination attached to an NFT, which can be helpful for updating information about the asset. ARC-19 and ARC-3 work together to provide mutable URLs.
Characteristics:
- MetaData off-chain (Any URL can be used, mostly IPFS.)
- Use the Reserve Address to update the url

## 3: On-chain (txn note) metadata NFTs : ARC-69
ARC-69 allows for the on-chain creation of metadata. This standard allows the creation of NFTs from an application and keeps everything on-chain.

## 4: On-Chain Mutable NFTs :  ARC-20
A ARC-20 "Smart ASA" is an Algorand Standard Asset (ASA) controlled by a Smart Contract that exposes methods to create, configure, transfer, freeze, and destroy the asset.

## Links
### MetaDatas:
- [ARC-16](https://github.com/algorandfoundation/ARCs/blob/main/ARCs/arc-0016.md)
### ASA NFTs:
#### Smart ASA
- [ARC-20](https://github.com/algorandfoundation/ARCs/blob/main/ARCs/arc-0020.md)
#### Royalty enforcer
- [ARC-18](https://github.com/algorandfoundation/ARCs/blob/main/ARCs/arc-0018.md)
#### Immutable
- [ARC-3](https://github.com/algorandfoundation/ARCs/blob/main/ARCs/arc-0003.md)
#### Metadata Mutable
- [ARC-69](https://github.com/algorandfoundation/ARCs/blob/main/ARCs/arc-0069.md)
#### SoulBound Token
- [ARC-71 Draft](https://github.com/algorandfoundation/ARCs/pull/179)
#### Discussions
- [Mutable data field on ASAs](https://github.com/algorand/go-algorand/issues/5264)
#### URL - Mutability:
- [ARC-19](https://github.com/algorandfoundation/ARCs/blob/main/ARCs/arc-0019.md)

### Smart-Contract NFTs:
- [ARC-72](https://github.com/algorandfoundation/ARCs/blob/main/ARCs/arc-0072.md)
#### ABI
- [ARC-4](https://github.com/algorandfoundation/ARCs/blob/main/ARCs/arc-0004.md)
#### Events
- [ARC-28](https://github.com/algorandfoundation/ARCs/blob/main/ARCs/arc-0028.md)
#### Interface Detection
- [ARC-73](https://github.com/algorandfoundation/ARCs/blob/main/ARCs/arc-0073.md)
#### Rest API
- [ARC-74](https://github.com/algorandfoundation/ARCs/blob/main/ARCs/arc-0074.md)

