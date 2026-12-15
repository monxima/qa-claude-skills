## File-level validation
| Validation Rule | Condition |
|-----------------|-----------|
| File type | Support only .xlsx file|
| File empty | Not support |   
| File has password protect| Not support|


## Column-level validation
| Column | Condition | Format |
|--------|-----------|---------|
| Order Ref | Required field|VARCHAR|
| Customer Type | Required field| Text  
| Customer / Company Name| Required field depends on Customer Type|Text
| Tax ID| Required field depends on Customer Type|Number
| Contact Person| Required field depends on Customer Type|Text
| Phone| Required field depends on Customer Type|Number
| SKU| Required field|VARCHAR
| Product| Required field|Text
| Quantity| Required field|Number
| Discount Code| Optional field|Text
| Delivery Date| Required field|YYYY-MM-DD
| Note| Optional field|Text


## Customer types
| Type | Required fields | Can buy |
|------|-----------------|---------|
| Individual | Name, phone|Single units|
| Company (juristic person) | Company name, Tax ID, contact person, phone| Single units or packs 


## Product list
| SKU | Product| Details | Unit price | Pack size (units) | Pack price| Stock (units)
|------|-----------------|------------|-------------------|-----------|---------------
| P-001 | iPhone 13 |128 GB, 6.1" display, Midnight / Blue| 25,900|5|120,000|100
| P-002 | iPhone Duo / Blue| 256 GB, dual screen, Black|42,900.25|5|200,000|100
| P-003| AirPods |2nd gen, charging case, White| 5,900|10|52,000|100
| P-004| iPad| 10.9", 64 GB, Wi-Fi, Silver|12,900|5|60,000|100
| P-005 | MacBook Air |13", M2, 256 GB SSD, Space Gray|36,900.50|3|105,000|100
| P-006| Apple Watch| SE, 40 mm, GPS, Starlight|8,900|No pack|-|100



## Discount codes
| Code | Discount |Applies to|Available uses|
|-----------------|-----------|
| SAVE20 | 20%| All SKUs|100
| IPHONE100 | 100 THB| P-001, P-002|100