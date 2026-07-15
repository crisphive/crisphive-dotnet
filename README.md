# Crisphive .NET

The official .NET SDK for the
[Crisphive API](https://docs.crisphive.com/).

Typed access to the public `/v1` API — customers, bookings, catalog, team and
fleet.

## Requirements

.NET 8.0+.

## Installation

```sh
dotnet add package Crisphive
```

## Authentication

Every request is authenticated with a secret API key sent as a bearer token.
Create keys from your Crisphive business dashboard. **The key prefix selects the
data environment:**

- `chsk_live_…` → live (production) data
- `chsk_test_…` → sandbox (isolated test) data

Load keys from the environment — never commit them.

## Usage

```csharp
using Crisphive.Api;
using Crisphive.Client;
using Crisphive.Model;

var config = new Configuration
{
    AccessToken = Environment.GetEnvironmentVariable("CRISPHIVE_API_KEY"), // SDK adds "Bearer "
};

var customers = new CustomerApi(config);

// List customers.
var res = customers.ListCustomers(page: 1, limit: 20);
foreach (var c in res.Data?.Customers ?? new List<CustomerListItem>())
{
    Console.WriteLine($"{c.Id} {c.FullName}");
}

// Create a customer.
try
{
    var body = new CustomerCreateRequest(fullName: "Ada Lovelace", email: "ada@example.com");
    var created = customers.CreateCustomer(body);
    Console.WriteLine($"created {created.Data.CustomerId}");
}
catch (ApiException e)
{
    Console.Error.WriteLine($"error {e.ErrorCode} {e.Message}");
}
```

## Pagination

List methods accept `page` / `limit` and return a `Meta` object (`total`,
`count`, `per_page`, `current_page`, `total_pages`).

## Idempotency

`Create*` calls (customers, bookings) accept an `Idempotency-Key` so retries
never create a duplicate.

## Errors

Non-2xx responses throw `ApiException`; inspect `e.ErrorCode` and `e.Message`
for the Crisphive error code.

## Documentation

- Docs: https://docs.crisphive.com
- API reference: https://docs.crisphive.com/technical-reference
- Webhooks: https://docs.crisphive.com/webhook

## License

[MIT](LICENSE)
