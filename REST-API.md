| Path             | Parameters                           | Method         | Return type    | Description   
| ---------------- | ------------------------------------ | -------------- | -------------- | ------------- 
| /userprofile     |                                      | GET/PUT/DELETE | Userprofile    | 
| /vendor          |                                      | GET/PUT/DELETE | Vendor         | 
| /vendors         |                                      | GET            | Vendor[]       | 
| /v/subscriptions |                                      | GET            | Subscription[] | 
| /u/subscriptions |                                      | GET            | Subscription[] | 
| /v/subscription  | CustomerId                           | GET/PUT/DELETE | Subscription   | Approved 
| /u/subscription  | VendorId                             | GET/PUT/DELETE | Subscription   | Create, pause, change schedule, delete
| /v/deliveries    | Start time, end time                 | GET            | Delivery[]     | Returns all deliveries for given time period for all subscribers. 
| /v/deliveries    | CustomerId, number of new deliveries, start date | POST           | Delivery[]     | Adds new deliveries to a given customer. 
| /v/deliveries    | Delivery[]                           | PUT            | Delivery[]     | User is a vendor that needs to change or cancel several deliveries
| /u/deliveries    | Start time, end time                 | GET            | Delivery[]     | User is a customer, returns all deliveries for that user in a given time period. 
| /delivery        | CustomerId, time                     | GET/PUT/DELETE | Delivery       | 
| /unpaidDeliveries| UserId, afterDate?, month            | GET            | number         | Returns number of deliveries for next billing period
| /v/deliveryDetails | Start time, end time               | GET            | DeliveryDetail[] | Returns subscription details per delivery
| /cancelDeliveries | Delivery[]                          | POST           |               | Lets users and vendor cancel one or more deliveries
| /singleVendor    |                                      | GET            | Vendor         |

<br>

### JSON format for types:
#### Userprofile:
```
{
  "fullname": "Jane Doe",
  "address": "Haugen 13",
  "phone": "123456",
  "email": "jane@doe.com",
  "allergies": ["løk", "melk"]
}
```

#### Vendor:
```
{
  "company": "Black's Cookery",
  "fullname": "Jack Black",
  "address": "Blokken 9",
  "phone": "123456",
  "schedule": [
    {
      "id": "1",
      "day": "tuesday",
      "time": "10",
      "menu": "Veggie lunch"
    }
  ]
}
```

#### Subscription:
```JSON
{
  "vendorId": "lunsjdamen@foodie.yum",
  "userId": "ingrid@unicorn.yay",
  "approved": true,
  "paused": false,
  "schedule": ["1", "2"],
  "noOfMeals": 1,
  "box": "Engangsboks"
}
```

#### UserSubscription:
```JSON
{
  "vendorId": "lunsjdamen@foodie.yum",
  "userId": "ingrid@unicorn.yay",
  "approved": true,
  "paused": false,
  "schedule": ["1", "2"],
  "noOfMeals": 1,
  "box": "Engangsboks",
  "fullname": "Jane Doe",
  "address": "Haugen 13",
  "phone": "123456",
  "email": "jane@doe.com",
  "allergies": ["løk", "melk"]
}
```

#### VendorSubscription:
```JSON
{
  "vendorId": "lunsjdamen@foodie.yum",
  "company": "Lunsj på hjul",
  "approved": true,
  "paused": false,
  "schedule": ["1", "2"],
  "noOfMeals": 1,
  "box": "Engangsboks"
}
``` 

#### Delivery:
```
{
  "vendorId": "lunsjdamen@foodie.yum",
  "userId": "ingrid@unicorn.yay",
  "deliverytime": "2018-12-10T13:49:51.141Z",
  "menu": "dinner",
  "cancelled": false, 
  "paid": false
}
```
  