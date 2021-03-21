| Access pattern                                                                     | Key condition                        |
| ---------------------------------------------------------------------------------- | ------------------------------------ | 
| Get vendor for a given vendorId                                                    | pk: v#vendorId, sk: v#vendorId
| Get customer for a given customerId                                                | pk: customerId, sk: customerId
| Get all vendors                                                                    | GSI pk: “Vendor”, GSI sk: *
| Get all subscriptions for a given vendorId                                         | pk: vendorId, sk: begins with c#
| Get all deliveries for a given vendor and given customer                           | pk: vendorId, sk: begins with c#customerId                   
| Get all deliveries for a given vendor and given customer within a given timeframe  | pk: vendorId, c#customerId#starttime < sk < c#customerId#endtime
| Add, edit or delete a delivery for given customer, given vendor and given time     | pk: vendorId, sk: c#customerId#date#time
| Add, edit or delete a given subscription                                           | pk: v#vendorId, sk: c#customerId

