**[1. Overview](#Overview)**  
**[2. Installation](#Installation)**  
**[3. Usage](#Usage)**  
**[4. APIs and Events](#APIs)**  
- [.createServer()](#API_server)  
- [.createClient()](#API_client)  
- [Server Class](#Server)  
  - [.send()](#API_ssend)  
  - [.broadcast()](#API_broadcast)  
  - Event: [message](#EVT_msg)  
- [Client Class](#Client)  
  - [.send()](#API_csend)  
  - Event: [open](#EVT_open)
  - Event: [close](#EVT_close)
  - Event: [ind](#EVT_ind)

**[5. Messaging Interface](#Interfaces)**  
- [Request Message](#Request)  
- [Response Message](#Response)  
- [Indication Message](#Indication)  
  
**[6. Message Data Model](#DataModel)**  
- [Request Model](#RequestData)  
- [Response Model](#ResponseData)  
- [Indication Model](#IndicationData)  

**[7. Appendix](#Appendix)**  
- [ncInfo object](#ncInfoObj)  
- [devInfo object](#devInfoObj)  
- [gadInfo object](#gadInfoObj)  
- [rptCfg object](#reportCfg)  
- [Gadget classId](#gadClasses)  
- [Status Code](#StatusCode)  
