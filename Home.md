End Point Pertama
Menu makanan
POST {{base_url}}/api/v1/product
GET {{base_url}}/api/v1/product
PUT {{base_url}}/api/v1/product/:id
DELETE {{base_url}}/api/v1/products/:id/soft-delete
PUT {{base_url}}/api/v1/product/:id/restore
DELETE {{base_url}}/api/v1/product/hard-delete/:id

End Point Kedua
Printers
POST {{base_url}}/api/v1/printers
GET {{base_url}}/api/v1/printers
PUT {{base_url}}/api/v1/printers
DELETE {{base_url}}/api/v1/printers/:id
PUT {{base_url}}/api/v1/printers/:id/restore
DELETE {{base_url}}/api/v1/printers/hard-delete/:id

End Point Ketiga
Table
POST {{base_url}}/api/v1/table
GET {{base_url}}/api/v1/table
PUT {{base_url}}/api/v1/table
DELETE {{base_url}}/api/v1/table/:id
PUT {{base_url}}/api/v1/table/restore/:id
DELETE {{base_url}}/api/v1/table/hard-delete/:id

End Point Keempat
Order
POST {{base_url}}/api/v1/neworder
End Point Kelima
Get Bill
GET {{base_url}}/api/v1/bill/:table_number


