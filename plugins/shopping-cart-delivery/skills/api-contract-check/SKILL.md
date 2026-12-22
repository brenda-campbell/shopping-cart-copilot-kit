---
name: api-contract-check
description: Compare shopping cart API calls in the UI with the API's OpenAPI contract and report mismatches. Use before adding or changing a cart endpoint call or handler.
---

# API contract check

1. Locate the OpenAPI contract in the API repository (for example `openapi.yaml`).
2. List each cart endpoint the change uses: method, path, request body and response fields.
3. Compare them with the contract and report any missing endpoint, field, type or status-code mismatch.
4. State which repository needs to change to resolve each mismatch.
