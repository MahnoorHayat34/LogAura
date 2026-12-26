# Wood Management System

A Computer Organization and Assembly Language (COAL) project written in 16-bit x86 assembly. The DOS menu connects inventory, sales, truck loading, financial reports and forest supply records.

## Sample run

These images show the text output from a local interpreter running the menu, stock and sales instructions in WoodManagement.asm. They use sample data. This run did not test an EMU8086 build or file operations.

### Main menu

Choose a number to open a module. Options 6 to 8 handle saved data.

![Main menu with nine choices](menu.png)

### Inventory

After adding sample stock for six wood types, choose Inventory Management and then View Inventory. Oak starts with 10 units at PKR 5,000 each.

![Stock and unit prices for six types of wood](inventory.png)

### Discounted sale

Selling two oak units gives a subtotal of PKR 10,000. A 10% discount brings the bill to PKR 9,000 and leaves eight units in stock.

![Sale details with the discount and remaining stock](sale.png)

### Sales summary

The summary records one sale and PKR 1,000 in discounts. The current program adds the sale amount to both revenue and profit, so the profit field does not account for costs.

![Summary of the first sale](report.png)

## Run in EMU8086

1. Open WoodManagement.asm, choose Emulate and start the program.
2. Press 1 for inventory, then 1 to add stock. Choose a wood type and enter a quantity.
3. Press a key to return to the menu. Choose 3 to check inventory or 6 to go back to the main menu.

Use a separate working directory for test runs. The program uses MyDATA.TXT for file operations.
