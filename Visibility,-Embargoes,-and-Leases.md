# Visibility

Valid values for `visibility` are:
- `open` ("Public")
- `authenticated` ("Institution")
- `restricted` ("Private")
- `embargo`*<sup>1</sup>*
- `lease`*<sup>1</sup>*

*<sup>1</sup> Additional metadata is required to import embargoes and leases. Refer further down in this doc for details*

## Importing Embargoes

To import an embargoed record, the following requirements must be met:

| Field | Valid value(s) |
| --------------------------- | ------------------------------- |
| `visibility` | `embargo` |
| `embargo_release_date` | Date (formatted `yyyy-mm-dd`) |
| `visibility_during_embargo` | `restricted` or `authenticated` |
| `visibility_after_embargo` | `authenticated` or `open` |

## Importing Leases

To import a leased record, the following requirements must be met:

| Field | Valid value(s) |
| --------------------------- | ------------------------------- |
| `visibility` | `lease` |
| `lease_expiration_date` | Date (formatted `yyyy-mm-dd`) |
| `visibility_during_lease` | `open` or `authenticated` |
| `visibility_after_lease` | `authenticated` or `restricted` |