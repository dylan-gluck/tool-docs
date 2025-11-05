# invoice - Generate invoices from the command line

Generate professional invoices in PDF format with customizable items, rates, taxes, and company details.

## Common Use Cases

- Generate a basic invoice with default values
- Create custom invoices with specific company details and line items
- Apply discounts and taxes to invoices
- Generate invoices from JSON or YAML configuration files
- Set payment due dates and custom invoice IDs

## Essential Flags

| Flag | Description |
|------|-------------|
| `-f, --from` | Issuing company name (default: "Project Folded, Inc.") |
| `-t, --to` | Recipient company name (default: "Untitled Corporation, Inc.") |
| `-i, --item` | Line items on invoice (default: [Paper Cranes]) |
| `-q, --quantity` | Quantities for each item (default: [2]) |
| `-r, --rate` | Price per unit for each item (default: [25.000000]) |
| `-c, --currency` | Currency code (default: "USD") |
| `--date` | Invoice date (default: current date) |
| `--due` | Payment due date (default: 14 days from invoice date) |
| `--id` | Invoice ID number (default: YYYYMMDD format) |
| `--title` | Invoice title (default: "INVOICE") |
| `-d, --discount` | Discount amount or percentage |
| `--tax` | Tax rate or amount |
| `-o, --output` | Output PDF file path (default: "invoice.pdf") |
| `-l, --logo` | Company logo file path |
| `-n, --note` | Additional note on invoice |
| `--import` | Load configuration from .json or .yaml file |

## Practical Examples

```bash
# Generate a basic invoice with defaults
invoice generate

# Create invoice with custom company details
invoice generate --from "My Company" --to "Client Name"

# Add multiple line items with quantities and rates
invoice generate -i "Design Work" -i "Development" -q 5 -q 10 -r 100 -r 150

# Apply discount and tax
invoice generate --discount 10 --tax 0.08

# Set custom dates and invoice ID
invoice generate --date "Nov 01, 2025" --due "Dec 01, 2025" --id "INV-2025-001"

# Generate with logo and custom note
invoice generate --logo company-logo.png --note "Thank you for your business"

# Load configuration from file
invoice generate --import invoice-config.json
```

## Important Notes

- Multiple items require parallel arrays: use `-i` multiple times with corresponding `-q` and `-r` values
- Output defaults to `invoice.pdf` in current directory; use `-o` to specify custom location
- Invoice configuration can be imported from JSON or YAML files using `--import`
- All date formats should follow the pattern shown in defaults (e.g., "Nov 04, 2025")
- Use `invoice [command] --help` for additional command documentation
