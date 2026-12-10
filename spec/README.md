# NetExplorerProxy Specification

### Diagrams  
- [Collection of Diagrams](./diagrams)

### ServiceList
- [NetExplorerProxy+services](./NetExplorerProxy+services.yaml)

### ProfileList and ProfileInstanceList
- [NetExplorerProxy+profiles](./NetExplorerProxy+profiles.yaml)
- [NetExplorerProxy+profileInstances](./NetExplorerProxy+profileInstances.yaml)

### ForwardingList
- [NetExplorerProxy+forwardings](./NetExplorerProxy+forwardings.yaml)

### Open API specification (Swagger)
- [NetExplorerProxy](./NetExplorerProxy.yaml)

### CONFIGfile (JSON)
- [NetExplorerProxy+config](./NetExplorerProxy+config.json)

### Comments

#### Services
The following table outlines, which services have been introduced with which spec version or which are to be planned for future releases currently.

| Version | Services | Deprecated/removed services |
|:---------|:------------------|:----------------|
| 1.0.0   | - */v1/provide-mac-table-of-all-devices*<br>- */v1/provide-mac-table-of-specific-device*<br>- */v1/read-current-mac-table-from-device*<br>- */v1/receive-current-mac-table-of-device*<br>- */v1/provide-list-of-connected-devices* | |
| 1.0.1   | | |
| 1.0.2   | | |
| 1.1.0   | - */v1/provide-list-of-devices-in-nep*<br>- */v1/provide-list-of-interfaces-per-device-in-nep*<br>- */v1/provide-general-information-of-devices*<br>- */v1/provide-actual-equipment-information-of-devices*<br>- */v1/provide-air-interface-general-information-of-devices*<br>- */v1/provide-air-interface-transmission-mode-lists-of-devices*<br>- */v1/provide-ethernet-container-general-information-of-devices*<br>- */v1/provide-wire-interface-general-information-of-devices* | |
| 1.2.0  | - */v1/provide-ltp-equipment-mappings* | - */v1/provide-list-of-connected-devices*: deprecated|
| 1.2.1  | | |
| 1.2.2  | | |
| 1.3.0  | - */v1/provide-sync-general-information-of-devices*<br>- */v1/provide-sync-fd-port-information-of-devices*<br>- */v1/provide-sync-state-information-of-devices*| |