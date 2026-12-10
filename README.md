# DANFE Viewer

Open Brazilian e-invoice (NF-e) XML files and see them as a printable DANFE, right in the browser. Any other XML becomes a clean, readable document.

**One HTML file · no install · no upload · no dependencies**

---

## Why

An NF-e is an XML file: complete and official, but almost impossible to read. To check an invoice, people usually need the issuer's system, an installed program, or a website that asks you to **upload** the file. That last option is a bad idea for documents full of tax IDs, addresses and amounts.

DANFE Viewer turns the XML into the familiar DANFE layout in a second, and **the file never leaves your computer**.

## Features

### NF-e → DANFE

When the file contains an `infNFe` element, the viewer draws a full DANFE:

- **Header:** issuer, entry/exit type, number, series, model, the 44-digit **access key** and its **Code 128 barcode**
- **Receipt stub** (*canhoto*) at the top
- **Authorization protocol**, operation type, state registration and CNPJ/CPF
- **Recipient**, **invoice and installments** (*fatura/duplicatas*) and **carrier and packages**
- **Tax totals:** ICMS, ICMS ST, II, IPI, PIS, COFINS, shipping, insurance, discounts and invoice total
- **Product table** with NCM, CST/CSOSN, CFOP, quantities, prices and rates. It also shows **ANVISA codes** and **batch tracking** (lot, quantity, manufacturing and expiry dates), which is useful for pharmaceutical and hospital purchases.
- **ISSQN** (service tax) and **additional information**

The viewer also warns you when something is off:

| Situation | Warning shown |
|---|---|
| Test environment (`tpAmb = 2`) | **TEST ENVIRONMENT — NO TAX VALUE** |
| No authorization protocol in the file | **INVOICE WITHOUT AUTHORIZATION PROTOCOL** |
| Protocol with a status other than authorized | The status code and reason from the tax authority |

### Any other XML → readable document

Not every XML is an invoice. For everything else, the viewer builds a document automatically:

- Tag names become readable labels (`dataEmissao` → *Data Emissao*, `valor_total` → *Valor total*)
- Simple fields are shown as a grid, and nested elements as titled sections
- **Repeated elements become a table** instead of an endless list
- Dates are shown as `dd/mm/yyyy`
- The digital signature block is hidden, because it is just noise to a human reader

### Convenience

- **Drag and drop** anywhere on the page, or use *Open XML*
- **Several files at once**, each on its own page
- Reads files declared as **ISO-8859-1** and other encodings, not just UTF-8
- **Print / Save as PDF** on A4, one document per page, without splitting table rows
- Clear error message for files that aren't valid XML

## How to use

**Online:** open the [live version](https://axchys.github.io/danfe-viewer/) and drop your XML on it. The files are still processed only in your browser.

**Offline:**

1. Download `index.html`.
2. Open it in any modern browser (Chrome, Edge, Firefox).
3. Drop one or more XML files on the page.
4. Click **Print / Save as PDF** if you need a copy.

## How it works

| Part | Approach |
|---|---|
| Parsing | The browser's native `DOMParser`, namespace-aware (`localName`), so it works with or without the NF-e namespace prefix |
| Encoding | Decodes as UTF-8 first, then re-decodes with the encoding declared in the XML header if it's different |
| Barcode | **Code 128 (set C)** implemented from scratch: the access key is encoded in digit pairs, the check digit is calculated, and the bars are drawn as SVG |
| Formatting | CNPJ/CPF, ZIP code, phone numbers, dates and Brazilian number format (`1.234,56`) |
| Safety | Every value from the XML is HTML-escaped before it reaches the page |
| Printing | A CSS `@media print` layout tuned for A4 |

The whole app is a single file with plain HTML, CSS and JavaScript, and no frameworks or libraries.

## Limitations

- It is a **viewing aid**. It doesn't replace the official DANFE issued by the invoicing system, and its labels are in English.
- It **doesn't validate** the digital signature or check the invoice with the tax authority. Use the national NF-e portal for that.
- The layout is designed for **NF-e (model 55)**. NFC-e files (model 65) open in the same layout, without the consumer receipt format or QR code.
- The issuer's logo is not shown.

## Project structure

```
danfe-viewer/
├── index.html    # the whole app
├── docs/
│   └── screenshot.png
└── README.md
```

## About this project

I built this tool through AI-assisted development. My part was defining what it should do, how the DANFE should look and how the generic XML mode should organize the data. I then tested it with real invoices and refined it until the output matched what people expect to see.

## License

[MIT](LICENSE)
