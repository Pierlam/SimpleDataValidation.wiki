# SimpleDataValidation — Help with Practical Use Cases

This document shows practical ways to use **SimpleDataValidation** in a .NET application.

```csharp
using SimpleDataValidation;
```

## Understanding the result

Validation methods return a `string`:
- `string.Empty`: the value is valid.
- A non-empty string: validation failed; the string contains the error message.

```csharp
string error = V.NotNullOrWhiteSpace("Customer name", customerName);

if (V.Error(error))
{
    // Show the error to the user
    Console.WriteLine(error);
}
```

The examples below use realistic sample values. The bank-card examples use test values from the unit tests; do not use them for real transactions.

---

## Use case 1 — Validate a customer registration

Imagine a registration form with a username, first name, and email address.

```csharp
string username = "john_smith";
string firstName = "John";
string email = "john.smith@example.com";

string usernameError = V.Define("Username", username)
    .AddNotNullOrWhiteSpace()
    .AddBetweenLength(3, 20)
    .AddFirstCharLetter()
    .Validate();

string firstNameError = V.Letters("First name", firstName);
string emailError = V.Email("Email", email);

if (V.Error(usernameError) || V.Error(firstNameError) || V.Error(emailError))
{
    Console.WriteLine(usernameError);
    Console.WriteLine(firstNameError);
    Console.WriteLine(emailError);
}
else
{
    // Registration data passed validation
}
```

Examples of rejected values:

```csharp
V.Define("Username", "jo")
    .AddBetweenLength(3, 20)
    .Validate();
// "Username must be between 3 and 20 characters long"

V.Letters("First name", "J0hn");
// "First name must contains only letter"

V.Email("Email", "john@");
// "Email must be a valid email address"
```

## Use case 2 — Validate a French postal code

A postal code is expected to contain exactly five digits.

```csharp
string postalCode = "38100";

string error = V.Define("Postal code", postalCode)
    .AddNotNullOrWhiteSpace()
    .AddExactLength(5)
    .Validate();

if (V.Error(error))
{
    Console.WriteLine(error);
}
```

```csharp
V.Digits("Postal code", "38A00");
// "Postal code must contains only digit"

V.ExactLength("Postal code", "3810", 5);
// "Postal code must be exactly 5 characters long"
```

Note: `ExactLength` checks the length; use `Digits` as well if you need to enforce numeric characters.

## Use case 3 — Validate a product reference

Suppose internal product references must start with `PRD-` and have a limited length.

```csharp
string productReference = "PRD-10428";

string error = V.Define("Product reference", productReference)
    .AddStartsWith("PRD-")
    .AddBetweenLength(8, 12)
    .Validate();
```

For a case-insensitive prefix:

```csharp
string productReference = "prd-10428";

string error = V.StartsWithCaseInsensitive(
    "Product reference",
    productReference,
    "PRD-");
```

## Use case 4 — Validate an uploaded filename

Suppose a user uploads a PDF invoice. Check its extension and ensure the name does not contain a forbidden substring.

```csharp
string fileName = "invoice_2026.pdf";

string extensionError = V.EndsWithCaseInsensitive(
    "File name",
    fileName,
    ".pdf");

string nameError = V.NotContainsCaseInsensitive(
    "File name",
    fileName,
    "confidential-temp");
```

These checks validate the supplied filename string only. They do not inspect the file contents or replace file-upload security controls.

## Use case 5 — Validate a date entered in a form

A date field accepts either `dd/MM/yyyy` or ISO format `yyyy-MM-dd`.

```csharp
string dateText = "10/12/2026";

string error = V.FormatDate(
    "Invoice date",
    dateText,
    new[] { "dd/MM/yyyy", "yyyy-MM-dd" });

if (V.Error(error))
{
    Console.WriteLine(error);
}
```

Examples:

```csharp
V.FormatDate("Invoice date", "2026-12-10",
    new[] { "dd/MM/yyyy", "yyyy-MM-dd" });
// string.Empty

V.FormatDate("Invoice date", "2026-27-25",
    new[] { "dd/MM/yyyy", "yyyy-MM-dd" });
// "Invoice date must be a valid date"
```

## Use case 6 — Check a start date against a specific date

If a field must match a specific `DateTime` value:

```csharp
DateTime expectedStartDate = new DateTime(2026, 12, 10);
DateTime submittedStartDate = new DateTime(2026, 12, 10);

string error = V.Equals("Start date", submittedStartDate, expectedStartDate);
```

This example compares equality. It does not check whether a date is in the past or future.

## Use case 7 — Validate a bank transfer IBAN

Check the IBAN entered by a customer before proceeding with the form.

```csharp
string iban = "GB82 WEST 1234 5698 7654 32";

string error = V.BankIban("IBAN", iban);

if (V.Ok(error))
{
    // IBAN validation passed
}
else
{
    Console.WriteLine(error);
}
```

The unit tests also show that the compact form and lowercase input are accepted:

```csharp
V.BankIban("IBAN", "GB82WEST12345698765432");
V.BankIban("IBAN", "gb82WEST12345698765432");
```

## Use case 8 — Validate a card number for an accepted network

For a payment form configured to accept Visa:

```csharp
string cardNumber = "4111 1111 4555 1142";

string error = V.BankCardNumber(
    "Card number",
    cardNumber,
    BankCardBank.Visa);
```

To accept Visa or Mastercard:

```csharp
string error = V.BankCardNumber(
    "Card number",
    cardNumber,
    BankCardBank.Visa | BankCardBank.Mastercard);
```

This validates the card number according to the selected network. It does not authorize or process a payment.

## Use case 9 — Return a single error or all rule errors

For a username that must be at least 5 characters long, contain `a`, and start with `x`:

```csharp
string username = "john";

string allErrors = V.Define("Username", username)
    .AddMinLength(5)
    .AddContains("a")
    .AddStartsWith("x")
    .Validate();
```

With the default behavior, validation continues through the rules and combines the errors. The unit test example returns:

```text
field must be at least 5 characters long - field must contain: a - field must starts with: x
```

If you only want the first error:

```csharp
string firstError = V.Define("Username", username)
    .AddMinLength(5)
    .AddContains("a")
    .AddStartsWith("x")
    .Validate(ValidOptions.StopOnFirstError);
```

This returns only the first failed rule's message.

## Use case 10 — Accept a value if at least one rule matches

For a value that may be either `"A"` or `"B"`:

```csharp
string value = "B";

string error = V.Define("Category", value)
    .AddEquals("A")
    .AddEquals("B")
    .ValidateMinOne();
```

`ValidateMinOne()` succeeds when at least one rule in the chain succeeds.

## Use case 11 — Apply custom messages to a form

You can provide your own messages for validations that should use application-specific wording.

```csharp
string customerNameError = V.NotNull(
    "Customer name",
    customerName,
    "Please enter the customer's name.");

string passwordError = V.MinLength(
    "Password",
    password,
    8,
    "Your password must contain at least 8 characters.");
```

Collect the messages and display them in the form:

```csharp
var errors = new List<string>();

if (V.Error(customerNameError))
    errors.Add(customerNameError);

if (V.Error(passwordError))
    errors.Add(passwordError);

if (errors.Count == 0)
{
    // Continue with the operation
}
else
{
    // Display errors to the user
}
```

## Use case 12 — Set the validation language for a context

Create an instance for a context that should use French messages:

```csharp
VInst validator = V.CreateInst("fr-fr");

string error = validator.Define("Nom client", customerName)
    .AddNotNullOrWhiteSpace()
    .AddMinLength(2)
    .Validate();
```

Set the language on an instance:

```csharp
validator.Setlanguage("en-gb");
```

You can also configure the message separator and final punctuation:

```csharp
validator.SetMessageSeparator(" | ");
validator.SetMessageEndDot();
```

The static default instance can be configured as well:

```csharp
V.Setlanguage("fr-fr");
V.SetMessageSeparator(" | ");
V.SetMessageEndDot();
```

---

## Quick reference

| Requirement | API |
|---|---|
| Required object | `V.NotNull` |
| Required non-empty text | `V.NotNullOrEmpty` |
| Required non-whitespace text | `V.NotNullOrWhiteSpace` / `V.Text` |
| Letters only | `V.Letters` |
| Digits only | `V.Digits` |
| Letters, digits, underscore | `V.LettersDigitsUnderscore` |
| Exact / min / max length | `V.ExactLength` / `V.MinLength` / `V.MaxLength` |
| Length range | `V.BetweenLength` |
| Prefix / suffix | `V.StartsWith` / `V.EndsWith` |
| Contains / excludes substring | `V.Contains` / `V.NotContains` |
| First character checks | `V.FirstCharIn` / `V.FirstCharNotIn` / `V.FirstCharLetter` |
| String / date equality | `V.Equals` |
| Date text format | `V.FormatDate` |
| Email | `V.EmailFormat` / `V.Email` / `V.EmailStrict` |
| IBAN | `V.BankIban` |
| Bank card network | `V.BankCardNumber` |
| Fluent validation chain | `V.Define(...).Add...().Validate()` |
| Return first failed rule | `Validate(ValidOptions.StopOnFirstError)` |
| Pass if one rule passes | `ValidateMinOne()` |
