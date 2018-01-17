# Request Call Repository
Request call repository holds request calls in form of properties. It is a properties file to store request call. The request call is json map supporting following keys.

 | key | Required | possible value | description |
 |-----|----------------|-------------|----------|
 | baseUrl | Required | Web service base url | default is `env.baseurl` |
 | endpoint | Optional | service endpoint | specify service end-point|
 | headers | Optional | json map of key-val pair | specify header to set in request|
 | method | Required | GET/POST/PUT/DELETE | Request method default is `GET`|
 | query-parameters | Optional | json map of key-val pair | specify query parameter to set in request|
 | form-parameters | Optional | json map of key-val pair | specify form parameter to set in request |
 | body | Optional | request body | specify request body to set in request |
 | reference  | Optional | reference request call | another request call from which this request call to be derived (since 2.1.13)|
 | parameters | Optional | json map of key-val pair | default values for the parameters in request call (since 2.1.13)|

Example request call in .properties file
```javascript
get.sample.call={'baseUrl':'${env.baseurl}','endPoint':'/myservice-endpoint','method':'GET','headers':{},'query-parameters':{'param1':'val1','param2':'val2'},'form-parameters':{},'body':''}
```
It is equivalent to
```javascript
get.sample.call={'endPoint':'/myservice-endpoint','query-parameters':{'param1':'val1','param2':'val2'}}
``` 
Request body in separate file:
You can have request body in separate file. To provide file provide value as `file:<filepath>`.

Example request call in xml file:
```xml
<get>
  <sample>
    <call>
    {
     'endPoint':'/myservice-endpoint',
     'query-parameters':
       {
       'param1':'val1',
       'param2':'val2'
       }
    }
    </call>
  </sample>
</get>
```
  