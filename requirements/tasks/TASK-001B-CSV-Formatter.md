# TASK-001B: Implement Basic CSV Formatter

## What to Do

Create a simple CSV formatting service that converts transaction objects into CSV rows with proper escaping and formatting.

## Checklist

- [ ] Create CSVFormatter class
- [ ] Implement formatHeader() method for CSV headers
- [ ] Implement formatRow(transaction) method
- [ ] Add proper string escaping for commas and quotes
- [ ] Handle null/empty values appropriately

## Related Requirements

- **Business Requirement**: [BR-001](../BR-001-Export-Transactions-CSV.md) - Export User Transactions to CSV
- **Technical Details**: [SR-001](../SR-001-CSV-File-Generation.md) - CSV File Generation System

## Definition of Done

- [ ] All checklist items completed
- [ ] Unit tests for formatting methods
- [ ] Test with special characters (commas, quotes, newlines)
- [ ] Verify output follows CSV standards

## Notes

Focus on RFC 4180 compliance. Start simple - streaming and large file handling comes later.
