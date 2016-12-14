<a name="RspCodes"></a>
## 4. RSP Status Code  
  
[**CAUTION**] The response code is TBD and is subject to change.  
  
| Code Id | Code Name      | Description                                                                        |
|---------|----------------|------------------------------------------------------------------------------------|
| 0       | 'success'      | Response is ok                                                                     |
| 1       | 'fail'         | Operation fails                                                                    |
| 2       | 'busy'         | Server or remote device is busy. Try later                                         |
| 3       | 'unavail'      | Remote device is unreachable, it may be offline or sleeping                        |
| 4       | 'badRequest'   | Request parameter in arguments cannot be recognized or given with wrong type       |
| 5       | 'notFound'     | The allocated device, gadget is not found                                          |
| 6       | 'notAllowed'   | Method is not allowed. For example, write a value to a read-only attribute         |
| 7       | 'unauthorized' | The operation is unauthorized                                                      |
| 8       | 'timeout'      | Request timeout                                                                    |

********************************************

<br />