| Path             | Parameters                           | Method         | Return type    | Describtion   
| ---------------- | ------------------------------------ | -------------- | -------------- | ------------- 
| /userinfo        |                                      | GET            | UserInfo       | 
| /vendors         |                                      | GET            | Vendor[]       | 
| /v/subscriptions |                                      | GET            | Subscription[] | 
| /c/subscriptions |                                      | GET            | Subscription[] | 
| /v/subscription  | CustomerId                           | GET/PUT/DELETE | Subscription   | Approved 
| /c/subscription  | VendorId                             | GET/PUT/DELETE | Subscription   | Paused, change schedule, delete
| /v/deliveries    | Start time, end time                 | GET            | Delivery[]     | Returns all deliveries for given time period for all subscribers. 
| /v/deliveries    | CustomerId, number of new deliveries | POST           | Delivery[]     | Adds new deliveries to a given customer. 
| /c/deliveries    | Start time, end time                 | GET            | Delivery[]     | User is a customer, returns all deliveries for that user in a given time period. 
| /delivery        | CustomerId, time                     | GET/PUT/DELETE | Delivery       | 

### JSON format for types:
#### UserInfo:
```
{
  "name": "Jane Doe",
  "address": "Haugen 13",
  "phone": "123456",
  "vendor": false
}
```

#### UserInfo:
```
{
  "name": "Jack Black",
  "address": "Haugen 13",
  "phone": "123456",
  "vendor": true,
  "schedule": [
    {
      "id": "1"
      "day": "tuesday",
      "time": "10"
      "menu": "Veggie lunch"
    }
  ]
}
```

#### Subscription:
```JSON
{
  "vendorId": "lunsjdamen@foodie.yum",
  "customerId": "ingrid@unicorn.yay",
  "approved": true,
  "paused": false,
  "schedule": ["1", "2"]
}
```

#### Delivery:
```{
  "time": "2018-12-10T13:49:51.141Z"
  "menu": "dinner"
}
```
  