### API : [GET] transaction detail
|    Method     |      Url      |    Description     | 
| ------------- | ------------- | -------------      |
| GET  | /transaction/:id?moneyBoxId=1234&employeeId=1  | get transaction detail by filter data with role of employee  | 

### example response
```json
{
    "data": {
        "id": 1,
        "moneyBoxId": "b51232ef-a44c-45b1-b47a-d50569f659d2",
        "totalMoney": 0.0,
        "status": "receive",
        "receiverBranch": "cash center",
        "senderBranch": "branch 1"
    },
    "message": "Success"
}
```
---
### API : [POST] create transaction
|    Method     |      Url      |    Description     | 
| ------------- | ------------- | -------------      |
| POST  | /transaction  | create transaction of money box and get box id  | 

### example request
```json
{
    "cratedBy": 1,
    "totalMoney": 100.00,
    "receiveBranchId": 1,
    "senderBranchId": 2
}
```

### example response
```json
{
    "data": {
        "transactionId": 7,
        "moneyBoxId": "c83419f5-bf3c-43e2-b91f-e7624b057bf0"
    },
    "message": "Success"
}
```
---
### API : [POST] update transaction
|    Method     |      Url      |    Description     | 
| ------------- | ------------- | -------------      |
| POST  | /transaction/update  | update transaction when staff receive money and count from money box  | 

### example request
```json
{
    "receiveBy": 1,
    "transactionId": 1,
    "moneyBoxId": "b51232ef-a44c-45b1-b47a-d50569f659d2",
    "receiveBranchId": 1,
    "totalMoney": 100.0
}
```

### example response
```json
{
    "data": "",
    "message": "Success"
}
```
---
### API : [POST] update location from money truck
|    Method     |      Url      |    Description     | 
| ------------- | ------------- | -------------      |
| POST  | /location | update location of money truck  | 

### example request
```json
{
    "truckId": 1,
    "lat": 100.000,
    "long": 100.000
}
```

### example response
```json
{
    "data": "",
    "message": "Success"
}
```
---
### API : [GET] total money from branch
|    Method     |      Url      |    Description     | 
| ------------- | ------------- | -------------      |
| GET  | /bank_money/:branch_id?employeeId=1  | get total money in branch  | 

### example response
```json
{
    "data": {
        "branch_id": 1,
        "totalMoney": 0.0
    },
    "message": "Success"
}
```
---
### API : [POST] update bank_money
|    Method     |      Url      |    Description     | 
| ------------- | ------------- | -------------      |
| POST  | /bank_money/update | update bank_money by branch | 

### example request
```json
{
    "employee_id": 1,
    "money": 100.00
}
```

### example response
```json
{
    "data": {
        "branch_id": 1,
        "totalMoney": 1000000.0
    },
    "message": "Success"
}
```
---
### API : [POST] webhook update currency
|    Method     |      Url      |    Description     | 
| ------------- | ------------- | -------------      |
| POST  | /currency/update | webhook update currency from F | 

### example request
```json
{
    "data": [
       {
         "currency": "USD",
         "value": "34" 
       }
    ]
}
```

### example response
```json
{
    "data": "",
    "message": "Success"
}
```
---