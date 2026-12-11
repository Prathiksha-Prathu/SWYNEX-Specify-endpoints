README — Inventory API

1. Project Overview

This project defines a proposed REST API for managing inventory records. It describes the endpoints, expected responses, and basic input validation.

2. Data Fields

The inventory records use these fields:

- "sku" — inventory item identifier
- "name" — item name
- "quantity" — available quantity
- "reorder_level" — quantity at which the item should be reordered
- "role" — user role

3. API Endpoints

Method| Endpoint| Purpose| Expected Response
GET| "/api/inventory"| Retrieve all inventory records| "200 OK"
GET| "/api/inventory/{sku}"| Retrieve one record by SKU| "200 OK" or "404 Not Found"
POST| "/api/inventory"| Add a new inventory record| "201 Created", "400 Bad Request", or "409 Conflict"
PATCH| "/api/inventory/{sku}"| Partially update an inventory record| "200 OK", "400 Bad Request", or "404 Not Found"

4. Validation Rules and Assumptions

- "sku" and "name" are required.
- "quantity" and "reorder_level" must be whole numbers that are zero or greater.
- "role" must be "owner", "agent", or "requester".
- A POST request must use a SKU that is not already in use.
- PATCH updates only the fields supplied in the request.
- Missing required fields or invalid values should be rejected.
- These are proposed rules and should be confirmed during implementation and testing.

5. Validation Tests

The validation template contains these test cases:

- T01 — Normal input: Expected result is "201 Created".
- T02 — Missing or empty input: Expected result is "400 Bad Request".
- T03 — Constraint violation: Expected result is "400 Bad Request".

The observed results, pass/fail status, and evidence are marked as pending because the API has not yet been tested.

6. Files

- "practice-data.csv" — original practice data
- "practice-data-working.csv" — working copy of the practice data
- "data-dictionary.csv" — description of the data fields
- "validation-template.csv" — validation test record
- "API-Contract" — proposed API endpoint specification
- "mock-input.json"  - sample JSON request input

7. Tools

Microsoft Excel was used to view the CSV files and complete the validation template. Microsoft Word was used to prepare the API contract. Notepad is being used to prepare this README.

8. Limitations

The API is currently documented as a proposal. It has not yet been implemented or tested. No successful API responses or test evidence are claimed.

9. Next Steps

Implement the endpoints, run the three validation tests, record the actual observed results, update pass/fail status, and attach screenshots as evidence.

## 10. Original-to-Output Workflow
1. Opened the original practice-data.csv file and reviewed its fields.
2. Checked data-dictionary.csv to understand the fields.
3. Saved a separate working copy named practice-data-working.csv.
4. Used the practice data to prepare the proposed API endpoints in the API Contract.
5. Entered three planned validation cases in validation-template.csv.
6. API testing and evidence collection are still pending.
