# Account Management Design

## Entities

### customers
| Field | Type | Rules | Why |
|---|---|---|---|
| id | number | Primary key | Identifies the customer |
| full_name | text | Required (added) | Synthetic name for testing |
| status | text | ACTIVE, BLOCKED, CLOSED | Controls what the customer can do |
| created_at | timestamp | Required (added) | Traceability |

### accounts
| Field | Type | Rules | Why |
|---|---|---|---|
| account_number | text | Primary key | Identifies the account |
| customer_id | number | Foreign key to customers.id | Owner of the account |
| status | text | ACTIVE, FROZEN, CLOSED | Controls transfers |
| balance | decimal | Required, 0 or more | Current money |
| currency | text | Required, e.g. EGP (added) | An amount means nothing without it |
| created_at | timestamp | Required (added) | Traceability |

### transactions
| Field | Type | Rules | Why |
|---|---|---|---|
| transaction_id | UUID | Primary key | Identifies the transfer |
| from_account | text | Foreign key to accounts | Money leaves here |
| to_account | text | Foreign key to accounts | Money arrives here |
| amount | decimal | Greater than 0 (added) | How much moves |
| currency | text | Required (added) | Must match both accounts |
| status | text | PENDING, COMPLETED, FAILED | Progress of the transfer |
| created_at | timestamp | Required | When it was requested |
| updated_at | timestamp | Required (added) | When the status last changed |

## Relationships
- One customer has zero or more accounts.
- Each account has exactly one owner (no joint accounts for now).
- One account can appear in many transactions, as sender or receiver.

## Operations
| Operation | Input | Output | Possible errors |
|---|---|---|---|
| Create account | customer id, currency | New account | Customer not found, customer not active |
| Get account | account number | Account details | Account not found |
| List customer's accounts | customer id | List of accounts | Customer not found |

## Business rules
- A balance never goes below zero.
- Only an ACTIVE customer can open an account.
- Both accounts in a transfer must be ACTIVE and use the same currency.
- from_account and to_account must be different.
- The debit and credit both happen, or neither does.
- Transactions are never deleted.

## Later improvements
- Idempotency key, to stop a retried request transferring twice.
- Ledger entries table, recording each debit and credit separately.