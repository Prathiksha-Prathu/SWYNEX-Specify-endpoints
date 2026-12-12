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
GET| "/api/inventory"| Retrieve all inventory records| 200 OK
GET| "/api/inventory/{sku}"| Retrieve one record by SKU| 200 OK or 404 Not Found
POST| "/api/inventory"| Add a new inventory record| 201 Created, 400 Bad Request, or 409 Conflict
PATCH| "/api/inventory/{sku}"| Partially update an inventory record| 200 OK, 400 Bad Request, or 404 Not Found

4. Validation Rules and Assumptions

- "sku" and "name" are required.
- "quantity" and "reorder_level" must be whole numbers that are zero or greater.
- "role" must be "owner", "agent", or "requester".
- A POST request must use a SKU that is not already in use.
- PATCH updates only the fields supplied in the request.
- Missing required fields or invalid values should be rejected.
- These are proposed rules and should be confirmed during implementation and testing.

5. Validation Tests

Three simulated Python validation tests were performed:

- T01 — Normal input: valid input accepted. Expected API response: 201 Created.
- T02 — Missing or empty input: empty SKU rejected. Expected API response: 400 Bad Request.
- T03 — Constraint violation: negative quantity (-5) rejected. Expected API response: 400 Bad Request.

All three simulated validation checks passed. These were Python validation simulations, not actual HTTP API tests. The API response codes above are expected responses only.

6. Files

- "practice-data.csv" — original practice data, preserved unchanged.
- "practice-data-working.csv" — separate working copy of the practice data.
- "data-dictionary.csv" — description of the data fields.
- "validation-template.csv" — validation test records and simulated results.
- "API-Contract.docx" — proposed API endpoint specification.
- "mock-input.json" — sample JSON request input.
- T01, T02 and T03 screenshots — evidence of simulated validation results.

7. Tools

- Visual Studio Code
- Python 3.14.7
- GitHub
- Microsoft Excel and Microsoft Word for working with project documents, where applicable.

8. Limitations

The API is currently documented as a proposal and has not been implemented. The three validation tests were simulated using Python. No live HTTP requests or actual API responses have been tested. The screenshots demonstrate simulated validation results only.

9. Next Steps

- Implement the proposed API endpoints.
- Run actual HTTP API tests.
- Record actual observed responses.
- Update the validation results based on API testing.
- Attach evidence of actual API requests and responses.

## 10. Original-to-Output Workflow

1. Opened the original "practice-data.csv" file and reviewed its fields.
2. Checked "data-dictionary.csv" to understand the fields.
3. Saved a separate working copy named "practice-data-working.csv".
4. Used the practice data to prepare the proposed API endpoints in the API Contract.
5. Entered three validation cases in "validation-template.csv".
6. Ran three simulated Python validation tests.
7. Recorded the simulated results in the validation template.
8. Captured and uploaded the three simulated test evidence screenshots to GitHub.
9. Preserved the original practice data unchanged.
