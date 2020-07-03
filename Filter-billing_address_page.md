Input: selectedMonth

Output: billingAddressOptions

# Step 1 : Get all order receiver company  + format with bill info

- Filter order receiver company has related with billing address (billing_address_id != null)
- add more info (as payment_base_date, bill_payment_date.day = bill_payment_date_day) save to variable checkingOrderReceiverCompany
-  if length === 0 => return []
Result 
```
checkingOrderReceiverCompanyKeyValue = {
    orderReceiverCompanyId1: {
        payment_base_date: DEPARTURE/ARRIVAL,
        bill_payment_date_day,
        payment_base_date,
        billing_address_id,
    }
}
```

# Step 2: Get all matched cargo (matching = true)
```
cargoMatched = [
    {
        order_receiver_company,
        departure_date,
        arrival_date,
    }, {
        ....
    }
]
```

# Step 3: Filter to get billAddressOptions
- init variable ```billAddressIds = []```
- checkingOrderReceiverCompanyIds = Object.keys(checkingOrderReceiverCompanyKeyValue)
- function ```checkIsInRangeOfBillBySelectedDate = () => true/false```
- Loop in matched cargo

+ check field `order_receiver_company`. 

---- If it is not included in ```checkingOrderReceiverCompanyIds```, break this item

---- If it is company has bill_address_id in billAddressIds, break this item

---- If it is included ```checkingOrderReceiverCompanyIds```, 

----------Get comparedDate: ```comparedDate = payment_base_date === 'DEPARTURE_DATE' ? matchedCargo.departure_date : 

matchedCargo.arrival_date```

--------- Compare date: call function `checkIsInRangeOfBillBySelectedDate(comparedDate) `
 
-----------------If result = true => push to billAddressIds

-----------------If false, break

- Format billAddressIds to billingAddressOptions
