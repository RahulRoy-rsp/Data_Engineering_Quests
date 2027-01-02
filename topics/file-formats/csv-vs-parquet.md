# How do CSV and Parquet differ, and what can go wrong when reading files?

## Interview-ready answer

A comma-separated values (CSV) file is plain text: it's easy to inspect and exchange, but the reader needs rules for separators, quotes, and data types. Parquet is a binary format that stores values by column within groups of rows and records their types. If I need to send a small order list to a partner, I'd use CSV with a written format agreement. If analysts regularly scan just `order_date` and `amount` across millions of orders, I'd prefer Parquet so the engine can skip reading other columns. Parquet needs a compatible tool; you can't inspect it in a text editor.

## Detailed explanation

Imagine a partner sends this file:

```csv
order_id,customer_name,order_date,amount
0017,"García, Ana",03/04/2025,12.50
```

1. **Parse the structure.** Use a CSV parser, not a split on commas. The quoted comma belongs to the customer name, so the data row has four fields, not five. Agree on delimiters, quotes, and headers in advance.
2. **Decode the text.** Agree on an encoding such as UTF-8; using the wrong one can corrupt `García` or cause a read failure. Define how blank fields differ from nulls.
3. **Validate the types.** Keep `0017` as text so it retains the leading zeros. `03/04/2025` could mean March 4 or April 3. Require an unambiguous format such as `2025-04-03` instead of guessing; parse money into a decimal type with the agreed precision.
4. **Write the typed rows.** Parquet can record the identifier as text, the date as a date, and the amount as a decimal. Similar values within a column often compress well. A query summing `amount` by date can read just those columns rather than processing the customer name and order ID too.

Writing Parquet does not fix a date already interpreted incorrectly. Validate inputs first and test that downstream readers agree on types, especially decimals and timestamps. CSV can also be compressed, but compression alone does not give it typed columns or column-level reads.

**Key takeaway:** CSV needs an explicit parsing contract; Parquet stores types and helps analytical engines read fewer columns.

## Further reading

- [Apache Parquet: Format overview](https://parquet.apache.org/docs/overview/) — explains column-oriented storage, compression, and encoding.
