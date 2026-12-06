# The Daily Crumb - Bakery Order and Billing App

**Course:** Introduction to Python Programming (DBTE7556)
**Student:** Nandika Pisharody, PNR 26030321027
**Instructor:** Dr. C. Komathi Jeyakaran
**Institution:** Symbiosis International University, Dubai

## What it does

The Daily Crumb is a Gradio app for a bakery in Dubai. The bakery assistant:

1. starts an order for a customer,
2. adds items with a price and a quantity,
3. adds offer codes,
4. shows a summary (total quantity and most expensive item),
5. generates the bill, and
6. saves every bill to a CSV file that can be searched again later, even after the app is restarted.

**Billing rules**

- Subtotal = sum of price x quantity for every item
- Discount = 15% of the subtotal when the subtotal is AED 120 or more
- VAT = 5% of the discounted amount
- Final amount = discounted amount + VAT

## Files

| File | What it is |
|---|---|
| `Phase_3_Nandika.ipynb` | The app: the `BakeryOrder` class, the button functions, the CSV storage and the Gradio screen |
| `orders.csv` | Sample data file with saved orders (one row per order) |
| `daily_crumb_logo.png` | Logo shown at the top of the app |
| `The_Daily_Crumb_Final_Report.pdf` | Final report with the test log |

## How to run

1. Open `Phase_3_Nandika.ipynb` in Google Colab.
2. Run the cells from top to bottom.
3. When the upload box appears, choose `daily_crumb_logo.png` from your computer.
4. Use the app that opens under the last code cell.

To see the sample records, upload `orders.csv` to the Colab Files panel (folder icon on the left) before you run the app. The Saved orders table fills from this file when the app opens.

## How to use the app

1. Enter the customer name and customer ID, then click **Start new order**.
2. Enter an item name, price and quantity, then click **Add item**. Repeat for each item.
3. Optionally enter an offer code and click **Add offer code**.
4. Click **Show summary** to see the total quantity and the most expensive item.
5. Choose **Yes** or **No** for "Payment completed?" and click **Generate bill**.
6. The bill is saved to `orders.csv`. Use **Retrieve saved orders** to search by customer ID, name or order ID.

## Input checks

- The price must be a number greater than zero (checked with try/except).
- The quantity must be a whole number greater than zero (checked with try/except).
- The customer name and ID cannot be blank.
- A bad entry shows a red message, and the items already in the cart are kept.

## Saved data

`orders.csv` has one row per order with these columns: Order ID, Date and time, Customer name, Customer ID, Items, Total quantity, Offer codes, Subtotal, Discount, VAT, Final amount, Paid.

Generating the bill again for the same order updates its row instead of adding a duplicate.

## Testing

21 of 21 tests passed. The test log is in section 3 of the final report. It covers normal inputs, boundary values (a subtotal of exactly AED 120 and of AED 119.99), invalid entries handled with try/except, corrected retries, and saving and retrieving records.

## Limitations

`orders.csv` is stored in the Colab session. Download it or save it to Google Drive to keep it if the runtime is deleted.

## AI use

Claude (Anthropic) was used to help write and fix the code, add the CSV storage, design the logo and draft the report. The full declaration is in section 5.5 of the final report.
