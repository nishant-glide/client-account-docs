# Payment Instructions API - Flow Explanation

## What Does This API Do?

When a partner calls our API with an account number, we return payment instructions showing them how to send money to that account. The instructions include all the necessary bank details like account numbers, routing numbers, SWIFT codes, etc. for different payment methods (ACH transfers, Wire transfers, etc.).

Think of it like this: A customer wants to fund their account, and they ask "How do I send you money?" This API gives them a step-by-step guide with all the bank details they need.

---

## Complete Flow (Step by Step)

### Step 1: API Request Comes In

**Endpoint**: `/clientaccount/v1/internal/account/instructions`

**Input**: Account number (for example, "ACC123456")

**What happens**: Partner hits our API asking "Give me payment instructions for account ACC123456"

---

### Step 2: Fetch Account Details from Database

We query the **`osiris_client_account`** table to get all information about this account.

**What we retrieve**:
```
- Account number
- Account type (like "wallet", "business-primary", "primary")
- Currency (USD, EUR, etc.)
- Company ID (which company this account belongs to)
- Client ID (which client owns this account)
- Business ID (if it's a business account)
- Provider (bank provider for payment accounts - usually "SVB")
- Wire Provider (bank provider for brokerage accounts - usually "WELLSFARGO")
- Bank Info (payment account bank details)
- Wire Bank Info (brokerage account bank details)
```

**Why do we get all this?** Because we need to know which bank details to show and which templates to use.

**If account doesn't exist**: We throw an error saying "Account not found".

---

### Step 3: Figure Out What Type of Account This Is

We have two categories of accounts:

**Payment Accounts**: Regular accounts for everyday transactions
- Examples: "wallet", "business-wallet"
- Use bank: SVB (Silicon Valley Bank)

**Brokerage Accounts**: Investment/securities accounts
- Examples: "primary", "business-primary"
- Use bank: Wells Fargo

**How do we decide?**
Simple rule: If the account type contains the word "primary", it's a brokerage account. Otherwise, it's a payment account.

```java
if (accountType.contains("primary")) {
    // This is a brokerage account
} else {
    // This is a payment account
}
```

**Why does this matter?** Because the same customer can have BOTH types of accounts, and each uses a different bank!

---

### Step 4: Select the Right Bank Details

Based on what we determined in Step 3:

**If it's a Payment Account** (like "wallet"):
- Use the `provider` field → "SVB"
- Use the `bankInfo` → SVB's account details
  - Account number: e.g., "3301856734"
  - Routing number: e.g., "121000248"
  - Bank name: "Silicon Valley Bank"

**If it's a Brokerage Account** (like "business-primary"):
- Use the `wireProvider` field → "WELLSFARGO"
- Use the `wireBankInfo` → Wells Fargo's account details
  - Account number: e.g., "8801234567"
  - Routing number: e.g., "121042882"
  - Bank name: "Wells Fargo Bank, N.A."

**Important**: The same account row in the database has BOTH sets of bank details. We just pick the right one based on the account type.

---

### Step 5: Query the Payment Configuration Table

Now we query the **`osiris_payment_method_config`** table to find the payment instruction templates.

**We search for a row matching**:
- `account_type` = the account type (e.g., "wallet")
- `provider` = the selected provider (e.g., "SVB")
- `currency` = the currency (e.g., "USD")
- Plus company/client/business ID matching (explained below)

---

### Step 5a: How the Database Filtering Works

The query has **two parts**:

#### Part 1: Basic Matching
```sql
WHERE account_type = 'wallet'
  AND provider = 'SVB'
  AND currency = 'USD'
  AND is_active = true
```

This filters down to rows that match the account's basic characteristics.

#### Part 2: Company Priority with Optional ID Matching

This is the smart part. We prefer company-specific configurations over default ones, but with flexibility.

**The Rules**:
1. If the config row has `company_id = 69`, the account must have `company_id = 69` (exact match)
2. If the config row has `client_id = 19433`, the account must have `client_id = 19433` (exact match)
3. **BUT** if the config row has `client_id = NULL`, it means "any client is fine" (wildcard)
4. Same logic for `business_id`

**Priority Order** (most specific first):
1. Company + Client + Business all match
2. Company + Client match, Business is NULL in config
3. Company + Business match, Client is NULL in config
4. Only Company matches, Client and Business are NULL in config
5. Client + Business match, Company is NULL in config
6. Only Client matches
7. Only Business matches
8. All are NULL (default configuration for everyone)

**Example**:

Let's say we have these rows in the config table:
- Row A: `company_id=69, client_id=19433, business_id=NULL`
- Row B: `company_id=69, client_id=NULL, business_id=NULL`
- Row C: `company_id=NULL, client_id=NULL, business_id=NULL`

And our account has: `company_id=69, client_id=19433, business_id=NULL`

**Which row wins?**
- Row A gets priority 1 (all three IDs match exactly)
- Row B gets priority 4 (only company matches)
- Row C gets priority 8 (default)

**Result**: We use Row A because it's the most specific match.

**The query uses `LIMIT 1`**, so we get exactly one row - the best match.

---

### Step 6: Get the Payment Templates

The config row we found contains a **`field_template`** column. This is a JSON array with payment method templates.

**Example field_template**:
```json
[
  {
    "paymentMethod": "ACH",
    "fields": {
      "Bank Name": "Silicon Valley Bank",
      "Account Type": "Checking",
      "Account Number": "{{bank_info.account_number}}",
      "Routing Number": "{{bank_info.routing_number}}",
      "Beneficiary Name": "{{business_or_client_name}}"
    }
  },
  {
    "paymentMethod": "WIRE",
    "fields": {
      "Bank Name": "Silicon Valley Bank",
      "SWIFT Code": "{{bank_info.swift_code}}",
      "Bank Address": "{{bank_info.bank_address}}",
      "Account Number": "{{bank_info.account_number}}",
      "Routing Number": "{{bank_info.routing_number}}",
      "Beneficiary Name": "{{business_or_client_name}}",
      "Beneficiary Address": "{{business_or_client_address}}"
    }
  }
]
```

**Important**: We use **ALL** templates from this row. No filtering in Java code. The database already gave us the right row, so all templates in it are relevant.

---

### Step 7: Replace Placeholders with Real Data

Each template has placeholders (things in `{{double curly braces}}`). We replace them with actual data.

**Placeholder Types**:

**1. Bank Info Fields**: `{{bank_info.field_name}}`
- `{{bank_info.account_number}}` → "3301856734"
- `{{bank_info.routing_number}}` → "121000248"
- `{{bank_info.swift_code}}` → "SVBKUS6S"
- `{{bank_info.bank_address}}` → "3003 Tasman Drive, Santa Clara, CA"

**2. Derived Fields**: `{{field_identifier}}`
- `{{business_or_client_name}}` → We look up the business name or client name
  - If it's a business account, we fetch the business company name
  - If it's a client account, we fetch the client's full name (first name + last name)
  - Fallback to account name if neither is available

- `{{business_or_client_address}}` → We construct the full address
  - If business: fetch business address
  - If client: fetch client address
  - Format: "123 Main St, San Francisco, CA, 94102"

**How we replace them**:
1. Check if the value has `{{` and `}}`
2. Extract what's inside the braces
3. If it has a dot (like `bank_info.account_number`), split it:
   - First part = table name ("bank_info")
   - Second part = field name ("account_number")
4. Get the value from the appropriate entity using reflection
5. Replace the placeholder with the actual value

---

### Step 8: Build Payment Instructions

For each template, we create a **PaymentInstruction** object:

```json
{
  "paymentMethod": "ACH",
  "fields": {
    "Bank Name": "Silicon Valley Bank",
    "Account Type": "Checking",
    "Account Number": "3301856734",
    "Routing Number": "121000248",
    "Recipient Name": "Bivo Inc.",
    "Beneficiary Name": "John Doe"
  }
}
```

All placeholders are now replaced with real values!

---

### Step 9: Return the Response

**Final Response Format**:
```json
{
  "accountNumber": "ACC123456",
  "currency": "USD",
  "paymentInstructions": [
    {
      "paymentMethod": "ACH",
      "fields": {
        "Bank Name": "Silicon Valley Bank",
        "Account Type": "Checking",
        "Account Number": "3301856734",
        "Routing Number": "121000248",
        "Recipient Name": "Bivo Inc.",
        "Beneficiary Name": "John Doe"
      }
    },
    {
      "paymentMethod": "WIRE",
      "fields": {
        "Bank Name": "Silicon Valley Bank",
        "SWIFT Code": "SVBKUS6S",
        "Bank Address": "3003 Tasman Drive, Santa Clara, CA 95054",
        "Account Number": "3301856734",
        "Routing Number": "121000248",
        "Recipient Name": "Bivo Inc.",
        "Beneficiary Name": "John Doe",
        "Beneficiary Address": "123 Main St, San Francisco, CA 94102"
      }
    }
  ]
}
```

The partner now has everything they need to send money to this account!

---

## Database Tables Used

### 1. osiris_client_account
**What it stores**: All client account information

**Key columns we use**:
- `account_identifier`: The account number
- `account_type`: Type like "wallet", "business-primary"
- `currency`: USD, EUR, etc.
- `company_id`: Which company owns this
- `client_identifier`: Which client owns this
- `business_id`: Which business (if applicable)
- `provider`: Payment bank provider (SVB)
- `wire_provider`: Brokerage bank provider (WELLSFARGO)
- `bank_info_id`: Links to payment bank details
- `wire_bank_info_id`: Links to brokerage bank details

### 2. osiris_bank_info
**What it stores**: Bank account details (account numbers, routing numbers, etc.)

**Key columns**:
- `account_number`: The bank account number
- `routing_number`: Bank routing number
- `swift_code`: SWIFT/BIC code for international wires
- `bank_address`: Physical address of the bank
- `bank_name`: Name of the bank

**Important**: Each client account references TWO bank_info records:
- One for payment operations (SVB)
- One for brokerage operations (Wells Fargo)

### 3. osiris_payment_method_config
**What it stores**: Payment instruction templates

**Key columns**:
- `account_type`: Filter by account type (e.g., "wallet")
- `provider`: Filter by provider (e.g., "SVB")
- `currency`: Filter by currency (e.g., "USD")
- `company_id`: Company-specific override (NULL = default for all)
- `client_id`: Client-specific override (NULL = any client)
- `business_id`: Business-specific override (NULL = any business)
- `field_template`: JSON array of payment templates
- `is_active`: Whether this config is active

---

## Key Concepts Explained

### Why Two Bank Accounts (bankInfo vs wireBankInfo)?

Think of a customer who has:
- **Checking account** at SVB for everyday payments → `bankInfo`
- **Investment account** at Wells Fargo for securities → `wireBankInfo`

When they ask "How do I fund my account?", the answer depends on WHICH account they're asking about:
- Funding their wallet? → Show SVB details
- Funding their brokerage? → Show Wells Fargo details

### Why Database Filtering + Application Processing?

**Database Filtering** (the WHERE clause):
- Finds the right configuration row based on account characteristics
- Handles company/client/business priority
- Fast and efficient
- Returns ONE row

**Application Processing** (Java code):
- Takes the templates from that ONE row
- Replaces placeholders with actual data
- Handles dynamic field resolution (like looking up client names)
- Builds the final response

### Why NULL Means "Wildcard"?

In the config table, NULL in `client_id` means "this config works for ANY client".

**Example**:
- Config with `company_id=69, client_id=NULL` → Works for ALL clients in company 69
- Config with `company_id=69, client_id=19433` → Only for client 19433 in company 69

This gives us flexibility: We can have default configs (all NULL) that work for everyone, and override them for specific companies, clients, or businesses when needed.

---

## Real-World Example

Let's walk through a complete example:

**Request**: `GET /account/instructions?accountNumber=ACCT001`

**Step 1**: Fetch account ACCT001
```
account_type: "wallet"
currency: "USD"
company_id: 69
client_id: 19433
business_id: NULL
provider: "SVB"
wire_provider: "WELLSFARGO"
bankInfo: {account_number: "3301856734", routing_number: "121000248", ...}
wireBankInfo: {account_number: "8801234567", ...}
```

**Step 2**: Determine account category
- "wallet" does NOT contain "primary" → This is a **Payment Account**

**Step 3**: Select bank details
- Use `provider = "SVB"`
- Use `bankInfo` (SVB account details)

**Step 4**: Query config table
```sql
WHERE account_type = 'wallet'
  AND provider = 'SVB'
  AND currency = 'USD'
  AND (company_id = 69 AND (client_id IS NULL OR client_id = 19433) ...)
ORDER BY [priority]
LIMIT 1
```

**Step 5**: Found config row
```
Row 14:
- company_id: 69
- client_id: 19433
- business_id: NULL
- provider: SVB
- account_type: wallet
- field_template: [ACH template, WIRE template]
```

**Step 6**: Process templates
- ACH template: Has placeholders
- WIRE template: Has placeholders

**Step 7**: Replace placeholders
- `{{bank_info.account_number}}` → "3301856734"
- `{{bank_info.routing_number}}` → "121000248"
- `{{business_or_client_name}}` → Fetch client 19433 → "John Doe"

**Step 8**: Build response
```json
{
  "accountNumber": "ACCT001",
  "currency": "USD",
  "paymentInstructions": [
    {
      "paymentMethod": "ACH",
      "fields": {
        "Bank Name": "Silicon Valley Bank",
        "Account Number": "3301856734",
        "Routing Number": "121000248",
        "Beneficiary Name": "John Doe"
      }
    },
    {
      "paymentMethod": "WIRE",
      "fields": {
        "Bank Name": "Silicon Valley Bank",
        "Account Number": "3301856734",
        "SWIFT Code": "SVBKUS6S",
        "Beneficiary Name": "John Doe"
      }
    }
  ]
}
```

**Done!** Partner can now use these instructions to send money.

---

## Summary

**What this API does**: Gives payment instructions for any account.

**How it works**:
1. Fetch account details
2. Determine if payment or brokerage account
3. Select the right bank (SVB or Wells Fargo)
4. Query config table with smart filtering (database level)
5. Get templates from the matched config
6. Replace placeholders with real bank details
7. Return formatted payment instructions

**Key innovation**: Two-level architecture:
- **Database** handles filtering to find the right config (fast, indexed)
- **Application** handles dynamic data (names, addresses, field replacement)

**Flexibility**: Can configure default templates for everyone, or override for specific companies, clients, or businesses.

**Result**: Partners get clear, accurate payment instructions showing exactly how to fund any account.