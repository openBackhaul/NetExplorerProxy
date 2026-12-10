# Sync Data Output Mapping

This document describes how the sync data data shall be mapped from cached data into the required output format.  

### General information

- The data will shall provided in csv format, with a header line
  - therefore, data will be flattened
- The service will return data for all devices, not just for a single device
  - optional filtering for a list of specific devices, will be supported via a related requestBody parameter

### Mappings

Data will be provided by separate services.  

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
  - `ssm-information`: *logical-termination-point/layer-protocol/synchronization-1-0:ssm-information*
  - `server-ltp`: related *logical-termination-point/server-ltp*
    - is an array, if the attribute contains multiple array items, the values shall be delimited by "|"

Note that there shall be a single line for each combination of mountName, uuid and localId, which contains ptpPortState and/or ssmInformation data.
Only those combinations are to be stored in the NEP database.
Other combinations are to be omitted.

#### 2. ForwardingDomain CurrentSourcePort information

Related service: */v1/provide-sync-fd-port-information-of-devices*

- general information:
  - `mount-name`
- from *forwarding-domain*:
  - `fd-uuid`: *forwarding-domain/uuid*
  - `fc-uuid`: *forwarding-domain/fc/uuid*
  - `fc-switch`: *forwarding-domain/fc/fc-switch/local-id*
  - `current-source-port`: *forwarding-domain/fc/fc-switch/control-parameters/synchronization-1-0:current-source-port*

Note that there shall be a single line for each unique combination of mountName, fdUuid, fcUuid and fcSwitch, which has a currentSourcePort.
Only those combinations are to be stored in the NEP database.
Other combinations are to be omitted.

#### 3. SyncPortState information

Related service: */v1/provide-sync-state-information-of-devices*

- general information:
  - `mount-name`
- from *synchronization-1-0:clock-collection*:
  - `local-id`: *synchronization-1-0:clock-collection/clock/local-id*
  - `run-mode`: *synchronization-1-0:clock-collection/clock/run-mode*

Note that there shall be a single line for each unique combination of mountName and local-id, where localId indicates *SYNC* or *PTP*.
Only those combinations are to be stored in the NEP database.
Other combinations are to be omitted.

---  

#### Examples: 

See examples for 529271128:

1. */v1/provide-sync-general-information-of-devices*:

```
"logical-termination-point": [
    {
        "uuid": "SYNC-2134639364",
        "server-ltp": [
            "ETH-2134639364"
        ],
        "ltp-augment-1-0:ltp-augment-pac": {
            "original-ltp-name": "LAN 1/6/4"
        },
        "layer-protocol": [
            {
                "local-id": "2134639364",
                "synchronization-1-0:ssm-information": "synchronization-1-0:CLOCK_QUALITY_LEVEL_NOT_YET_DEFINED"
            }
        ]
    },
    {
        "uuid": "PTP-1",
        "server-ltp": [
            "ETH-2134639367"
        ],
        "ltp-augment-1-0:ltp-augment-pac": {
            "original-ltp-name": "Clock Port 1"
        },
        "layer-protocol": [
            {
                "local-id": "1",
                "synchronization-1-0:ptp-in-band-pac": {
                    "ptp-port-state": "synchronization-1-0:PTP_PORT_STATE_SLAVE"
                }
            }
        ]
    },
...
]
```


Compiled response data:  
```
mount-name;uuid;local-id;timestamp;original-ltp-name;ptp-port-state;ssm-information;server-ltp
529271128;SYNC-2134639364;2134639364;2024-12-11T16:00:00+01:00;LAN 1/6/4;;synchronization-1-0:CLOCK_QUALITY_LEVEL_NOT_YET_DEFINED;ETH-2134639364
529271128;PTP-1;1;2024-12-11T16:00:00+01:00;Clock Port 1;synchronization-1-0:PTP_PORT_STATE_SLAVE;;ETH-2134639367

```

2. */v1/provide-sync-fd-port-information-of-devices*:

```
"forwarding-domain": [
{
    "uuid": "MACFD-CB"
},
{
    "uuid": "SYNCFD-1",
    "fc": [
        {
            "uuid": "SYNCFC-1",
            "fc-switch": [
                {
                    "local-id": "1",
                    "control-parameters": {
                        "synchronization-1-0:current-source-port": "SYNC-2134639367"
                    }
                }
            ]
        }
    ]
},
```

Compiled response data:  
```
mount-name;fd-uuid;fc-uuid;fc-switch;current-source-port
529271128;SYNCFD-1;SYNCFC-1;1;SYNC-2134639367
```


3. */v1/provide-sync-state-information-of-devices*:

```
"synchronization-1-0:clock-collection": {
    "clock": [
        {
            "local-id": "SYNC",
            "run-mode": "core-model-1-4:RUN_MODE_LOCKED"
        },
        {
            "local-id": "PTP",
            "run-mode": "core-model-1-4:RUN_MODE_LOCKED"
        }
    ]
},
```


Compiled response data:  
```
mount-name;local-id;run-mode
529271128;SYNC;core-model-1-4:RUN_MODE_LOCKED
529271128;PTP;core-model-1-4:RUN_MODE_LOCKED
```

[go up to CyclicDataRetrievalMappings](CyclicDataRetrievalProcess.md)