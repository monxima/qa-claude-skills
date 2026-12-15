Background
A store sells Apple products to individual customers and to companies. Sales staff need a simple system to record customer orders. This assignment covers the order creation feature only.

User story
As a sales staff member, I want to create orders for customers, one by one or by uploading an Excel file, so that customers can buy Apple products and I can see the total price for each customer.
A sample Excel order file is provided separately.



## Requirements
| Area | ID | Requirement  |
|------|----|--------------|
| Order form | REQ-1 |Sales staff can create an order for an individual customer or a company customer.
| Order form | REQ-2 |The system collects the customer details that each customer type needs       
| Order form | REQ-3 |Staff selects a product, chooses single units or packs, and enters the quantity.
| Order form | REQ-4 |Staff selects a delivery date and can add a note.
| Excel upload| REQ-5 |Staff can create many orders at once by uploading an Excel file (see the sample file).
| Excel upload | REQ-6 |Invalid rows in the file are handled properly.
| Excel upload | REQ-7 |After the file is processed, the system returns a summary Excel file with Customer / Company Name and Total Price, total price is summed by Customer / Company Name.
| Excel upload | REQ-8 |Staff can apply a discount code to an order