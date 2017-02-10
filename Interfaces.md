<a name="Interfaces"></a>  
## Interfaces  
  
In freebird, the web-Client and Server communicates with each other through websocket along with a JSON message. 
The `__intf` field in a message can be 'REQ', 'RSP' or 'IND' to denote the interface.  
  
<a name="Request"></a>
### Request  
  
- **Direction**:  
    Client sends to Server to request something or to ask the server to perform an operation.  
- **Interface**:  
    __intf = 'REQ'  
- **Message keys**:  
    { __intf, subsys, seq, id, cmd, args }  
  
    | Property | Type            | Description                                                                                                               |
    |----------|-----------------|---------------------------------------------------------------------------------------------------------------------------|
    | __intf   | String          | 'REQ'                                                                                                                     |
    | subsys   | String          | Only 3 types accepted. They are 'net', 'dev', and 'gad' to denote which subsystem is this message going to                |
    | seq      | Number          | Sequence number of this REQ/RSP transaction                                                                               |
    | id       | Number          | Id of the sender. id is meaningless if `subsys === 'net'`. id is **device id** if `subsys === 'dev'`. id is **gadget id** if `subsys === 'gad'`. It is noticed that id = 0 is reserved for the freebird web-Client and Server |
    | cmd      | String          | Command Identifier corresponding to the API name                                                                          |
    | args     | Object          | A value-object that contains command arguments. Please see section [Request Data Model](https://github.com/freebirdjs/freebird-rpc/wiki/Data-Model#request) to learn more about the `args` data object |
  
- **Message Example**:  
  
    ```js
    { 
        __intf: 'REQ',
        subsys: 'net',
        seq: 3,
        id: 0,
        cmd: 'getDevs',
        args: {
            ids: [ 2, 4, 18, 61 ]
        }
    }
    ```
********************************************
  
<br />
  
<a name="Response"></a>
### Response  
  
- **Direction**:  
    Server responds to Client with the results of the client asking for.  
- **Interface**:  
    __intf = 'RSP'  
- **Message keys**:  
    { __intf, subsys, seq, id, cmd, status, data }  
  
    | Property | Type            | Description                                                                                                                        |
    |----------|-----------------|------------------------------------------------------------------------------------------------------------------------------------|
    | __intf   | String          | 'RSP'                                                                                                                              |
    | subsys   | String          | Only 3 types accepted. They are 'net', 'dev', and 'gad' to denote which subsystem is this message coming from                      |
    | seq      | Number          | Sequence number of this REQ/RSP transaction                                                                                        |
    | id       | Number          | Id of the sender. id is meaningless if `subsys === 'net'`. id is **device id** if `subsys === 'dev'`. id is **gadget id** if `subsys === 'gad'`. It is noticed that id = 0 is reserved for the freebird web-Client and Server  |
    | cmd      | String          | Command Identifier corresponding to the API name                                                                                   |
    | status   | Number          | [Status code of the response](https://github.com/freebirdjs/freebird-rpc/wiki/RSP-Status-Code#rsp-status-code)                                                                                           |
    | data     | Depends         | Data along with the response. To learn more about the data format corresponding to each command, please see section [Response Data Model](https://github.com/freebirdjs/freebird-rpc/wiki/Data-Model#response). |
  
- **Message Example**:  
  
    ```js
    { 
        __intf: 'RSP',
        subsys: 'net',
        seq: 17,
        id: 0,
        cmd: 'getAllDevIds',
        status: 0,
        data: {
            ids: [ 2, 4, 18, 61 ]
        }
    }
    ```
********************************************
  
<br />
  
<a name="Indication"></a>
### Indication  
  
- **Direction**:  
    Server indicates Client  
- **Interface**:  
    __intf = 'IND'  
- **Message keys**:  
    { __intf, subsys, type, id, data }  

    | Property | Type            | Description                                                                                                                                 |
    |----------|-----------------|---------------------------------------------------------------------------------------------------------------------------------------------|
    | __intf   | String          | 'IND'                                                                                                                                       |
    | subsys   | String          | Only 3 types accepted. They are 'net', 'dev', and 'gad' to denote which subsystem is this indication coming from                            |
    | type     | String          | There are few types of indication accepted, such as 'attrsChanged'. Please see section [Indication types](#IndTypes) for details            |
    | id       | Number          | Id of the sender. id is meaningless if `subsys === 'net'`. id is **device id** if `subsys === 'dev'`. id is **gadget id** if `subsys === 'gad'` |
    | data     | Depends         | Data along with the indication. Please see section [Indication Data Model](https://github.com/freebirdjs/freebird-rpc/wiki/Data-Model#indication) to learn more about the indication data format  |
  
<a name="IndTypes"></a>
- **Indication types**:  
   
    | subsys  | Indication Type      | Description                                                                                    |
    |---------|----------------------|------------------------------------------------------------------------------------------------|
    | net     | 'error'              | Netcore error occurs                                                                           |
    | net     | 'started'            | A netcore is started                                                                           |
    | net     | 'stopped'            | A netcore is stopped                                                                           |
    | net     | 'enabled'            | A netcore is enabled                                                                           |
    | net     | 'disabled'           | A netcore is disabled                                                                          |
    | net     | 'permitJoining'      | A netcore is now allowing devices to join the network                                          |
    | net     | 'bannedDevIncoming'  | A banned device is trying to join the network                                                  |
    | net     | 'bannedGadIncoming'  | A banned gadget is trying to join the network                                                  |
    | net     | 'bannedDevReporting' | A banned device is trying to report its attributes                                             |
    | net     | 'bannedGadReporting' | A banned gadget is trying to report its attributes                                             |
    | dev     | 'error'              | Device error occurs                                                                            |
    | dev     | 'devIncoming'        | A new device is incoming                                                                       |
    | dev     | 'devLeaving'         | A device is leaving                                                                            |
    | dev     | 'netChanged'         | Network information of a device has changed                                                    |
    | dev     | 'statusChanged'      | Status of a device has changed. The status can be 'online', 'sleep', 'offline', and 'unknown'  |
    | dev     | 'propsChanged'       | Meta-property(ies) of a device has changed                                                     |
    | dev     | 'attrsChanged'       | Attribue(s) on a device has changed                                                            |
    | gad     | 'error'              | Gadget error occurs                                                                            |
    | gad     | 'gadIncoming'        | A new gadget is incoming                                                                       |
    | gad     | 'gadLeaving'         | A gadget is leaving                                                                            |
    | gad     | 'panelChanged'       | Panel information of a gadget has changed                                                      |
    | gad     | 'propsChanged'       | Meta-property(ies) of a gadget has changed                                                     |
    | gad     | 'attrsChanged'       | Attribue(s) on a gadget has changed                                                            |
    | gad     | 'attrsReport'        | A report message of certain attribute(s) on a gadget                                           |


- **Message Example**:  
  
    ```js
    { 
        __intf: 'IND',
        subsys: 'gad',
        type: 'attrsChanged',
        id: 147,            // sender of this indication is a gadget with id = 147
        data: {
            sensorValue: 24
        }
    }
    ```
  
********************************************
  
<br />