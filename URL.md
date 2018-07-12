## URL
### Home
- `/`
### Block
- `/block/:blockNumber`
  - Show block information corresponding to blockNumber
  - ex) /block/1
- `/block/:blockHash`
  - Show block information corresponding to blockHash
  - ex) /block/0x767571cbb21b35c50cb62a7502fe34d11455e5573079802379633a742cb300ed
- `/blocks`
  - Show latest blocks
### Parcel
- `/parcel/:parcelHash`
  - Show parcel information corresponding to parcelHash
  - ex) /parcel/0x767571cbb21b35c50cb62a7502fe34d11455e5573079802379633a742cb300ed
- `/parcels`
  - Show latest parcels
- `/parcels-pending`
  - Show pending parcels
### Transaction
- `/tx/:txHash`
  - Show transaction information corresponding to txHash
  - ex) /tx/0x767571cbb21b35c50cb62a7502fe34d11455e5573079802379633a742cb300ed
- `/txs`
  - Show latest transactions
### Asset
- `/asset/:assetType`
  - Show asset scheme information corresponding to assetType
  - ex) /asset/0x767571cbb21b35c50cb62a7502fe34d11455e5573079802379633a742cb300ed
### Address
- `/addr-platform/:address`
  - Show balance and history of changing balange corresponding to plaform address
  - ex) /addrPlatform/ccaqqqkaap2nqe3zrmlhc983jy80zu08gefawqwxtzfvcec6z2qskfdrhcgc34rh
- `/addr-asset/:address`
  - Show utxo and transaction history corresponding to asset transfer address
  - ex) /addrAsset/ccaqqqkaap2nqe3zrmlhc983jy80zu08gefawqwxtzfvcec6z2qskfdrhcgc34rh
