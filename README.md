# CrateClock

Age outstanding returnable crates by customer and container type with oldest-first returns and excess-return warnings.

**बकाया क्रेट और देरी के दिन देखें।**

[Download ZIP](https://github.com/rahulsharma7700/CrateClock/archive/refs/heads/main.zip) · [Example input](example.csv) · [MIT license](LICENSE)

## Run offline

1. Extract the ZIP and open **index.html** in a recent browser. The built-in example runs immediately.
2. Keep the column names and order. Paste a table from a spreadsheet or open a UTF-8 CSV or TSV file.
3. Select **Analyze rows**. Review the highlighted results and export CSV or JSON.

हिन्दी में उपयोग करने के लिए ZIP निकालें और index.html खोलें। उदाहरण के अनुसार अपना डेटा डालें। Analyze rows दबाएँ और रिपोर्ट डाउनलोड करें।

## Input and assumptions

Enter all issues and returns from zero balance. Use the same report date in every row. Issue before return on the same row. Extra returns stay unmatched. A crate becomes overdue after the stated number of days on its issue row.

```csv
customer,kind,day,out,back,terms,asOf
C1,blue,2026-01-01,10,0,5,2026-01-12
C1,blue,2026-01-11,4,6,5,2026-01-12
C2,red,2026-01-10,2,3,3,2026-01-12
C3,red,2026-01-12,3,0,2,2026-01-12
```

The example produces 3 results, with 2 marked for review. Expected statuses in order are **overdue**, **extra returns**, **OK**.

## Limits and privacy

- Runs locally without packages, analytics, remote APIs or sign-up. Reloading resets the example. Use synthetic identifiers for sensitive data.
- Up to 5,000 records and 1 MB per file. No blank fields. Leading and trailing whitespace is trimmed. Use decimal points without thousands separators. The preview shows up to 300 results. Exports include all results.
- CSV export prefixes text beginning with common spreadsheet formula characters with an apostrophe. Use JSON for exact string values. Review externally supplied files before opening them in spreadsheet software.
- Results depend on the supplied records and rules above. Investigate flags before taking action. This tool never modifies your source file.

## Test or contribute

Run `node --test test.mjs` with Node.js 22 or newer. Tests exercise the engine inside index.html and simulate the page controls with a minimal DOM. For changes, add a synthetic edge case and explain the expected result. Keep private business data out of issues and pull requests.

MIT licensed for personal and commercial use. Keep the copyright and license notice when redistributing.
