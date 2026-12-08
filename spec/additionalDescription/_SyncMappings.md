# Sync Data Output Mapping

This document describes how the sync data data shall be mapped from cached data into the required output format.  

### General information

- The data will shall provided in csv format, with a header line
  - therefore, data will be flattened
- The service will return data for all devices, not just for a single device
  - optional filtering for a list of specific devices, will be supported via a related requestBody parameter

### Mappings

A single service for sync data is sufficient.  

#### 1. General Sync information

Related service: */v1/provide-sync-general-information-of-devices*  

The following data for all (target) devices should be gathered into the following columns:

- general information:
  - `mount-name`
  - `uuid`: *logical-termination-point/uuid*
  - `local-id`: *logical-termination-point/layer-protocol/uuid*
  - `timestamp`: the timestamp from when the data was gathered by the cyclic process and written to NEP cache. It just needs to be by a single of the services mentioned in this document.
  - `original-ltp-name`: related *ltp-augment-1-0:ltp-augment-pac/original-ltp-name*
  - `ptp-port-state`: *logical-termination-point/layer-protocol/synchronization-1-0:ptp-in-band-pac/ptp-port-state*
  - `synchronization-1-0:ssm-information`: *logical-termination-point/layer-protocol/synchronization-1-0:ssm-information*
  - `server-ltp`: related *logical-termination-point/server-ltp*
    - is an array, if the attribute contains multiple array items, the values shall be delimited by "|"

Note that there shall be a single line for each combination of mountName, uuid and localId.

#### 2. ForwardingDomain CurrentSourcePort information

Related service: */v1/provide-sync-fd-port-information-of-devices*

- general information:
  - `mount-name`
- from *forwarding-domain*:
  - `fd-uuid`: *forwarding-domain/uuid*
  - `fc-uuid`: *forwarding-domain/fc/uuid*
  - `fc-switch`: *forwarding-domain/fc/fc-switch/local-id*
  - `current-source-port`: *forwarding-domain/fc/fc-switch/control-parameters/synchronization-1-0:current-source-port*

Note that there shall be a single line for each unique combination of mountName, fdUuid, fcUuid and fcSwitch.

#### 3. SyncPortState information

Related service: */v1/provide-sync-state-information-of-devices*

- general information:
  - `mount-name`
- from *synchronization-1-0:clock-collection*:
  - `local-id`: *synchronization-1-0:clock-collection/clock/local-id*
  - `run-mode`: *synchronization-1-0:clock-collection/clock/run-mode*

Note that there shall be a single line for each unique combination of mountName and local-id.











See example for 100250001:
```
{
  "uuid": "ETY-2134639491",
  "operational-state": "core-model-1-4:OPERATIONAL_STATE_DISABLED",
  "layer-protocol": [
      {
          "local-id": "2134639491",
          "wire-interface-2-0:wire-interface-pac": {
              "wire-interface-status": {
                  "interface-status": "wire-interface-2-0:INTERFACE_STATUS_TYPE_DOWN",
                  "pmd-kind-cur": "1000BASE_FD"
              },
              "wire-interface-configuration": {
                  "interface-name": "VendorX interfaceName",
                  "fixed-pmd-kind": "1000BASE_FD"
              },
              "wire-interface-capability": {
                  "supported-pmd-kind-list": [
                      {
                        "pmd-name": "NOT_YET_DEFINED",
                        "duplex": "wire-interface-2-0:DUPLEX_TYPE_NOT_YET_DEFINED",
                        "speed": "NOT_YET_DEFINED"
                      },
                      {
                        "pmd-name": "1000BASE_FD",
                        "duplex": "wire-interface-2-0:DUPLEX_TYPE_FULL_DUPLEX",
                        "speed": "1000Mbit/s"
                    }
                  ]
              }
          },
          "administrative-state": "core-model-1-4:ADMINISTRATIVE_STATE_UNLOCKED"
      }
  ],
  "ltp-augment-1-0:ltp-augment-pac": {
      "original-ltp-name": "LAN 1/7/3"
  }
},
```

Compiled response data:  
```
mount-name;uuid;operational-state;local-id;timestamp;administrative-state;original-ltp-name;interface-name;fixed-pmd-kind;interface-status;pmd-kind-cur;pmd-name;duplex;speed
100250001;ETY-2134639491;DISABLED;2134639491;2024-12-11T16:00:00+01:00;core-model-1-4:UNLOCKED;LAN 1/7/3;VendorX interfaceName;1000BASE_FD;DOWN;1000BASE_FD;NOT_YET_DEFINED;NOT_YET_DEFINED;NOT_YET_DEFINED;
100250001;ETY-2134639491;DISABLED;2134639491;2024-12-11T16:00:00+01:00;core-model-1-4:UNLOCKED;LAN 1/7/3;VendorX interfaceName;1000BASE_FD;DOWN;1000BASE_FD;1000BASE_FD;FULL_DUPLEX;1000Mbit/s
```

[go up to CyclicDataRetrievalMappings](CyclicDataRetrievalProcess.md)