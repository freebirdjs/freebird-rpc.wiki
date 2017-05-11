<br />
  
**freebird-rpc** exports its functionalities with two methods createServer() and createClient() to create a RPC server and a client, respectively. The **_Server class is used by the freebird framework_**, and the Client class is for app developers.  


### Client and Server Creation

| API                                     | Description                                                                                    |
|-----------------------------------------|------------------------------------------------------------------------------------------------|
| [createClient()](#API_client)           | Create the websocket RPC client.                                                               |
| [createServer()](#API_server)           | Create the websocket RPC server on top of a http server.                                       |

### Client Class

| API and Event                           | Description                                                                                    |
|-----------------------------------------|------------------------------------------------------------------------------------------------|
| [send()](#API_csend)                    | Send request to the freefird server.                                                           |
| ['open'](#EVT_open)                     | Fires when the connection is open and ready for communication.                                 |
| ['close'](#EVT_close)                   | Fires when the connection is closed.                                                           |
| ['ind'](#EVT_ind)                       | Fires when an indication received from the freefird server.                                    |


### Server Class

| API and Event                           | Description                                                                                    |
|-----------------------------------------|------------------------------------------------------------------------------------------------|
| [send()](#API_ssend)                    | Send response to the client with results of the client asking for.                             |
| [broadcast()](#API_broadcast)           | Broadcast the indication message to all clients.                                               |
| ['message'](#EVT_msg)                   | Triggered when the server receives a request from the client.                                  |


<a name="API_client"></a>  
<br/>
*************************************************
### .createClient(addr[, options])  

Create the websocket RPC client.  

**Arguments:**  

1. `addr` (_String_): host address and port.  
2. `options` (_Object_): An optional object to set up the websocket client. Please refer to websocket official [ws.md](https://github.com/websockets/ws/blob/master/doc/ws.md#new-wswebsocketaddress-protocols-options) for more details about this `options`.  

**Returns:**  

- (*Object*): `rpcClient`  

**Example:**  

```js
var rpcClient = fbRpc.createClient('ws://192.168.1.108:3000');
```


<a name="API_server"></a>  
<br/>
*************************************************
### .createServer(httpServer)  

Create the websocket RPC server on top of a http server.  

**Arguments:**  

1. `httpServer` (_Object_): A Node.js HTTP server.  

**Returns:**  

- (*Object*): `rpcServer`  

**Example:**  

```js
var http = require('http'),
    fbRpc = require('freebird-rpc'),
    httpServer,
    rpcServer;

httpServer = http.createServer().listen(3000);
rpcServer = fbRpc.createServer(httpServer);
```

## Client Class

<a name="Client"></a> 
<br/>
*************************************************

## Client Class  

`fbRpc.createClient()` returns an instance of the Client class. The instance, which is denoted as `rpcClient` in this document, 
 is essentially a WebSocket client for real-time bidirectional communications with WebSocket servers.

<a name="API_csend"></a>    
*************************************************
### .send(subsys, cmd, args, callback)  

Send the request message to the server for requesting something or asking the server to perform an operation.  

**Arguments:**  

1. `subSys` (_String_): Only 3 types are accepted. They are 'net', 'dev', and 'gad' to denote which subsystem is this message referring to.  
2. `cmd` (_String_): Command identifier, which is simply the API name that can be found in the **_Command Name**_ column of the [Request Data Model](#RequestData), i.e. `'getAllDevIds'`, `'getDevs'`, `'permitJoin'`.  
3. `args` (_Object_): A value-object as the argument for a command. The corresponding argument for each command is listed in the _**Arguments_** column of **Request Data Model**.  
4. `callback` (_Function_): `function (err, result) {}`. Get called when the server respond to this client.  
    * `'err'` (_Error_): Error object.  
    * `'result'` (_Object_): result is an object of `{ status, data }`, where `status` is a code defined by [RSP Status Code](#StatusCode) and `data` is a response object shaped with the [Response Data Model](#ResponseData) format.  

**Returns:**  

- (_None_)  

**Example:**  

```js
rpcClient.send('net', 'getAllDevIds', { ncName: 'freebird-netcore-ble' }, function (err, result) {
    if (err) {
        console.log(err);
    } else {
        console.log(result);

        // result is 
        // {
        //     status: 205,
        //     data: {
        //         ids: [ 1, 5, 8, 15, 27 ]
        //     }
        // }
    }    
});
```

<a name="EVT_open"></a>  
<br />  
*************************************************
### .on('open', function () {})  

Fires when the connection is open and ready for communication.  

**Arguments of the listener**  

- (_None_)  

**Example:**  

```js  
rpcClient.on('open', function () {
    // You can now communicate with the RPC server
});
```  

<a name="EVT_close"></a>  
<br />   
*************************************************  
### .on('close', function (code, reason) {})  

Fires when the connection is closed.  

**Arguments of the listener**  

1. `code` (_Number_): `code` is a numeric value to indicate the status code explaining why the connection has been closed.  
2. `reason` (_String_): `reason` is a human-readable string explaining why the connection has been closed.  

**Example:**  

```js  
rpcClient.on('close', function (code, reason) {
    console.log('Connection is closed because the reason: ' + reason);
});
```  

<a name="EVT_ind"></a>  
<br />  
*************************************************  
### .on('ind', function (msg) {})  

Fires when an indication received from the server.  

**Arguments of the listener**  

1. `msg` (_Object_): A message object with fields `'subsys'`, `'type'`, `'id'` and `'data'`  
    * `subsys` (_String_): Can be 'net', 'dev', or 'gad' to denote which subsystem is this indication coming from.  
    * `type` (_String_): Indication types. Please see section [Indication types](#IndTypes) for details.  
    * `id` (_Number_): Id of the sender. 
        - `id` is meaningless if `subsys === 'net'`.
        - `id` refers to **device id** if `subsys === 'dev'`.
        - `id` refers to **gadget id** if `subsys === 'gad'`  
    * `data` (_Object_): Data along with the indication. Please see section [Indication Data Model](#IndicationData) to learn more about the indication data format.  

**Example:**  

```js  
rpcClient.on('ind', function (msg) {
    console.log(msg);
});
```  

## Server Class

<a name="Server"></a> 
<br/>
*************************************************
## Server Class  

`fbRpc.createServer()` returns an instance of the Server class. The instance, which is denoted as `rpcServer` in this document, is essentially a WebSocket server for real-time bidirectional communications with WebSocket clients.  

<a name="API_ssend"></a> 
*************************************************
### .send(msg, callback)  

Send response message to the client with results of the client asking for.  

**Arguments:**  

1. `msg` (_Object_): `msg` must at least have `clientId` and `data` fields, where `clientId` is used to identify the client you want to send the message to, and `data` is the message to transmit out. `data` must be an object shaped with [Response Message](#Response) format, and it must be serialized to a JSON string when transmitting.  
2. `callback` (_Function_): `function (err, bytes) { ... }`. Get called after message send off. The argument `bytes` tells how many bytes were sent.  

**Returns:**  

- (_None_)  

**Example:**  

```js
var sendData = {
    __intf: 'RSP',
    subsys: 'net',
    seq: 5,
    id: null,
    cmd: 'getAllDevIds',
    status: 205,
    data: {
        ids: [ 1, 2, 3, 8, 12 ]
    }
};

sendData = JSON.stringify(sendData);

rpcServer.send({ clientId: 'client01', data: sendData }, function (err, bytes) {
    if (err)
        console.log(err);
    else
        console.log(bytes + ' bytes were sent');
});
```

<a name="API_broadcast"></a>
<br />  
*************************************************
### .broadcast(msg, callback)  

Broadcast the indication message to all clients.  

**Arguments:**  

1. `msg` (_Object_): `msg` must has the `data` field. `data` is the message to transmit out which must be shaped with [Indication Message](#Indication) format, and it must be serialized to a JSON string when transmitting.  
2. `callback` (_Function_): `function (err, bytes) { ... }`. Get called after message send off. The argument `bytes` tells how many bytes were sent.  

**Returns:**  

- (_None_)  

**Example:**  

```js
var broadcastData = {
    __intf: 'IND',
    subsys: 'net',
    type: 'started',
    id: null,
    data: { netcore: 'freebird-netcore-ble' }
};

broadcastData = JSON.stringify(broadcastData);

rpcServer.broadcast({ data: broadcastData }, function (err, bytes) {
    if (err)
        console.log(err);
    else
        console.log(bytes + ' bytes were sent');
});
```

<a name="EVT_msg"></a>  
<br />  
*************************************************  
### .on('message', function (msg) {})  

The `'message'` event is triggered when the server receives a request from the client.   

**Arguments of the listener**  

1. `msg` (_Object_): `msg` contains `clientId` and `data` properties. `clientId` is to help the freebird determine which client sends the message, and `data` is the received message which is the serialized JSON string of [Request Data Object](#RequestData).  

**Example:**  

```js
rpcServer.on('message', function (msg) {
    console.log(msg.data);  // a JSON string

    msg.data = JSON.parse(msg.data);    // parse to an object
});
```

