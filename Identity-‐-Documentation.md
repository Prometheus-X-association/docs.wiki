# Prometheus-X Work Packages 1.4 & 1.5 Documentation

## Context

This documentation summarizes the locations and operating modes of the deliverables of the Identity module, whose specifications are [here](https://github.com/Prometheus-X-association/docs/wiki/Identity-%E2%80%90-Technical-specifications#prometheus-x-work-packages-14--15-specifications).

## List of delivered Open Source components

Reminder of the expected Open Source components:

* Catalog_directory contract
	* EVM-compatible smart contract & ABI
	* Documentation (including call methods)
	* Client code for Web integration of the catalog directory

* Catalog_administration contract
	* EVM-compatible Smart contract & ABI
	* Documentation (including call methods)
	* Client code for Web integration of the credentials & descriptions directory

* Authentication Component via did:ethr: Allows authentication via DID and verification of credentials. Integrated with catalog_app, it enables the appropriate rights for catalog users.

* Signature Component via did:ethr: Incorporated into the catalog_app code, it particularly allows the signing of self-descriptions.

* Component for Publishing Descriptions on IPFS

## Deliverables

### Catalog_directory Contract

* **Summary:** The `Catalog_directory Contract` is an EVM-compatible smart contract designed to manage a directory of catalogs accredited by the Prometheus-X association, allowing their official recognition within the ecosystem. An instance of the `Catalog_directory contract` is currently deployed [on the Avalanche-Fuji testnet](https://testnet.snowtrace.io/address/0x9A4821b0F5b6343AB27297cf96E8B4c6b8464136/contract/43113/code?chainId=43113)
* **Location of deliverables:**
 	* [EVM-compatible Smart contract](https://github.com/Prometheus-X-association/Prometheus-X-catalogs-directory/tree/master/contracts) & [ABI](https://github.com/Prometheus-X-association/Prometheus-X-catalogs-directory/blob/master/artifacts/contracts/IPrometheusXCatalogsDirectory.sol/IPrometheusXCatalogsDirectory.json)
	* [Documentation (including call methods)](https://github.com/Prometheus-X-association/Prometheus-X-catalogs-directory)
	* [Client code for Web integration of the catalog directory](https://github.com/Prometheus-X-association/Prometheus-X-catalogs-directory/blob/master/public/index.html)

### Catalog_administration contract

* **Summary:** The `Catalog_administration contract` is an EVM-compatible smart contract designed to model, issue, and distribute credentials (identity, authorization credentials: for example, "ecosystem_owner" or "ecosystem_data_user"., etc) in the form of SBT (SoulBound Token, non-transferable NFTs). An instance of the `Catalog_administration contract` is allowing issuance of Identity Credentials has been deployed [on the Avalanche-Fuji testnet](https://testnet.snowtrace.io/token/0x370C1fbef3749d7FdA233f4383753EC416402dD5/contract/code?chainId=43113).
* **Location of deliverables:**
	* [EVM-compatible smart contract](https://github.com/Prometheus-X-association/3videnz-RevealableConsensualSBT/tree/master/contracts/usecases) & [ABI](https://github.com/Prometheus-X-association/3videnz-RevealableConsensualSBT/blob/master/artifacts/contracts/usecases/EvidenzRevealableConsensualSBT.sol/EvidenzRevealableConsensualSBT.json)
	* [Documentation (including call methods)](https://github.com/Prometheus-X-association/3videnz-RevealableConsensualSBT)
	* [Client code for Web integration of the credentials & descriptions directory](https://github.com/Prometheus-X-association/3videnz-RevealableConsensualSBT/blob/master/public/index.html)

### Authentication Component via did:ethr

* **Summary:** Allows authentication via DID and verification of credentials. Integrated with catalog_app, it enables the appropriate rights for catalog users.
* **[Deliverable location and documentation](https://github.com/Prometheus-X-association/3videnz-siwed-react)**

### Signature Component via did:ethr
* **Summary:** Incorporated into the catalog_app code, it particularly allows the signing of self-descriptions.
* **[Deliverable location and documentation](https://github.com/Prometheus-X-association/3videnz-siwed-react)**

### Component for Publishing Descriptions on IPFS
* **Summary:** Incorporated into the catalog_app code, it particularly allows the recording of self-descriptions in a decentralized storage environment (IPFS).
* **[Deliverable location and documentation](https://github.com/Prometheus-X-association/ipfs-descriptions-publisher/tree/main)**
