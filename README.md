# income-calculator

A small Java command-line tool that estimates a freelancer's yearly income, VAT (KDV) and income tax under the Turkish tax system. It reads twelve months of invoices and expenses and prints a monthly and year-end report.

> Türkçe: Yurt içi ve yurt dışı faturaların, gösterilebilecek giderlerle birlikte hesaplanıp vergilendirilmesiyle ilgili rapor üreten bir proje.

## What it does

- Calculates monthly income and the VAT left to pay after deducting VAT on expenses (0%, 1%, 8% and 18% rates).
- Handles domestic invoices and VAT-exempt invoices issued abroad.
- Applies the progressive income tax brackets (15% to 40%) and the quarterly provisional tax.
- Prints a year-end summary that compares the figures with and without expense deductions.
- Can read live USD, EUR and gold rates from a bank's public page to convert foreign-currency invoices.

## Requirements

- Java 8 or newer
- Maven 3.x

## Usage

1. Fill in your own data in `src/main/resources/`. Both files are tab-separated, one line per month, and are empty in this repository:
   - `oncekiFaturalar.txt` holds the monthly invoices.
   - `oncekiGiderler.txt` holds the monthly expenses.
2. Build and run:

   ```sh
   mvn compile exec:java -Dexec.mainClass=i.am.firestartrr.YillikGelirGiderHesapTahminiWithData
   ```

## Notes

- The tax brackets in `GibTarife.java` are fixed values from the year the project was written. Update them for the year you are calculating.
- This is a personal estimation tool, not tax advice.
- The live exchange rates come from scraping a web page, so that part can break whenever the page changes.

## License

GPL-3.0, see [LICENSE](LICENSE).
