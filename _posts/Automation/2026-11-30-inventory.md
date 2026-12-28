---
layout: post
title: Adele | Product Inventory Management System
date: 2026-11-30
categories: Automation
---

**Project Overview**

- Goal: Create a centralized product inventory management system for two salon locations (Downtown and North York).
- Existing platforms:
  - Google Sheets: Product catalogue and inventory reference.
  - Square: Point-of-sale (POS) system and existing product catalogue.
  - Vercel: Existing website/application.
- Main objective:
  - Track product quantities at each location.
  - Record incoming shipments, customer purchases, staff purchases, and internal salon usage.
  - Keep inventory information synchronized across platforms.
  - Make it easy for employees to update inventory without manually editing spreadsheets.

---

**Stage 1: Creating the Product Catalogue (Google Sheets)**

*Initial problem:*
- Products were being sold at two different salon locations.
- There was no centralized, organized reference containing product information, prices, and quantities.
- Employees needed an easy way to identify products and check their availability.

*Initial approach:*
- Created a separate Product Info & Inventory sheet.
- Added the following fields:
  - Product name
  - Product photo
  - Retail price
  - Staff price (직원가)
  - Product details / 제품 특징
  - North York inventory
  - Downtown inventory
- Added product descriptions in both English and Korean.
- Simplified product descriptions to explain:
  - What the product is.
  - What type of hair it is suitable for.
  - What hair concerns it addresses.
  - What results or finish customers can expect.

*Product identification:*
- Used photographs of actual products to identify their names, sizes, and variations.
- Added photographs beside the corresponding product rows.
- Distinguished between similar products based on their packaging and labels.

*Inventory organization:*
- Separated inventory by location.
- Recorded existing quantities based on physical counts.
- Added products that were not currently available with a Downtown inventory count of 0.
- Separated Milbon products by hair type:
  - Fine Hair
  - Medium Hair
  - Coarse Hair
- Created individual rows for each product variation instead of combining them into one entry.

*Important consideration:*
- Products with different sizes or hair-type variations must have separate inventory records.
- A single product name is not sufficient to identify inventory accurately.

---

**Stage 2: Product Photography and File Management**

*Problem:*
- Product photos initially appeared as temporary external image links.
- Some images eventually stopped displaying.
- Google Sheets returned errors when attempting to display certain uploaded photos.
- Some iPhone photographs were in HEIC format.

*Troubleshooting:*
- Investigated using Google Drive as a centralized location for product photographs.
- Converted HEIC photographs into JPG format.
- Organized photographs by product.
- Attempted to use image links in Google Sheets.
- Distinguished between:
  - A clickable link to a photograph.
  - An image displayed directly inside a spreadsheet cell.

*Preferred solution:*
- Store permanent product photographs in Google Drive.
- Use stable image URLs or insert images directly into Google Sheets cells.
- Match each image to the correct product variation.
- Prefer photographs showing the product packaging and box when available.

*Lesson learned:*
- A photograph being accessible through Google Drive does not automatically mean it can be displayed inside Google Sheets.
- Image permissions, file formats, and URL accessibility must be considered.

---

**Stage 3: Establishing Inventory Rules**

*Problem:*
- Products can leave inventory for different reasons.
- Not every product leaving the salon represents a customer sale.

Identified four main inventory movements:

1. Customer purchase (고객 구매)
   - Customer purchases a product.
   - Inventory decreases by the quantity sold.

2. Incoming shipment (입고)
   - New products arrive at the salon.
   - Inventory increases by the quantity received.
   - Employees verify the actual quantity received before updating inventory.

3. Staff purchase (직원 구매)
   - Employees purchase products at a discounted staff price.
   - Inventory decreases.
   - The transaction must record the employee's name and actual amount paid.
   - Payment can be made in cash or by card.

4. Internal salon usage (매장 사용)
   - Employees take products for use on customers during salon services.
   - No payment is collected.
   - Inventory decreases.
   - The transaction is recorded as internal usage rather than a sale.

*Important distinction:*
- Staff purchases and internal salon usage must not be categorized together.
- Staff purchases generate revenue.
- Internal usage represents business consumption.

*Example:*
- One 1,000 mL shampoo bottle is taken from retail inventory and opened for salon use.
- Record one unit as internal usage.
- Do not record every pump used on individual customers.

---

**Stage 4: Integrating Square with the Inventory System**

*Objective:*
- Reduce manual inventory updates.
- Automatically synchronize inventory when products are sold.
- Keep the existing Square POS system as the primary source of customer sales transactions.

*Proposed architecture:*

Google Sheets → Product reference and reporting

Square → POS transactions and sellable inventory

Vercel → Custom inventory management interface

*Proposed workflow:*

**A. Customer purchases through Square**
- Employee scans or selects the product in Square.
- Customer completes payment.
- Square records the transaction.
- Inventory decreases automatically.
- Square sends an inventory update to the Vercel application.
- Google Sheets reflects the updated quantity.

**B. Cash purchases**
- Cash purchases must still be recorded as itemized transactions.
- Employee selects the product in Square.
- Payment method is recorded as cash.
- Square deducts the corresponding inventory.
- Avoid recording the same sale separately in both Square and Vercel.

**C. Incoming shipments**
- Employee opens the inventory management page.
- Selects the appropriate location.
- Scans the product barcode or searches for the product.
- Enters the quantity received.
- Optionally uploads a photograph of the supplier invoice.
- Confirms the actual quantity received.
- Inventory increases in Square.
- Updated quantities appear in Vercel and Google Sheets.

**D. Staff purchases**
- Employee selects the product.
- Applies the approved staff price.
- Records the employee purchasing the product.
- Records the payment method (cash or card).
- Transaction is recorded and inventory decreases.

**E. Internal salon usage**
- Employee opens the inventory management page.
- Selects "Salon Use / 매장 사용".
- Scans or searches for the product.
- Enters the quantity taken.
- Records the employee's name.
- Confirms the transaction.
- Inventory decreases without generating a customer sale.

---

**Stage 5: Proposed Vercel Inventory Interface**

*Objective:*
- Give employees a simple interface to manage inventory without accessing the spreadsheet directly.

*Proposed features:*

1. Product catalogue
   - Product photograph.
   - Product name and size.
   - Retail price.
   - Staff price.
   - English and Korean product descriptions.
   - Current inventory by location.

2. Receive inventory (입고)
   - Select location.
   - Scan barcode or search product.
   - Enter quantity received.
   - Upload invoice photograph.
   - Confirm delivery.

3. Record salon usage (매장 사용)
   - Select product.
   - Enter quantity.
   - Select employee.
   - Record reason or additional notes.

4. Staff purchases (직원 구매)
   - Select product.
   - Apply staff pricing.
   - Record employee name.
   - Record payment method.

5. Inventory history (입출고 내역)
   - Transaction date and time.
   - Product name.
   - Location.
   - Quantity added or removed.
   - Transaction type.
   - Employee responsible.
   - Related Square transaction ID, if applicable.

---

**Stage 6: Inventory Synchronization and Data Integrity**

*Potential technical challenges:*

- Duplicate inventory deductions when Square and Vercel both process the same sale.
- Failed API requests resulting in inconsistent quantities.
- Products with similar names but different sizes or variations.
- Employees forgetting to record internal product usage.
- Incorrect quantities entered during shipment receiving.
- Inventory discrepancies between physical stock and recorded stock.

*Proposed solutions:*

- Assign a unique product/variation ID to every inventory item.
- Use Square's catalog IDs to match products across platforms.
- Use Square webhooks to receive transaction and inventory updates.
- Implement duplicate-event prevention using transaction/event IDs.
- Maintain a separate inventory movement history.
- Record the location associated with every transaction.
- Implement error handling and retry mechanisms for failed synchronization.
- Perform periodic physical inventory counts.

*Inventory calculation:*

Current inventory = Opening inventory + Incoming shipments - Customer sales - Staff purchases - Internal salon usage + Returns and adjustments.

*Important:*
- Every inventory movement should be recorded exactly once.
- Square and Vercel should not independently deduct inventory for the same transaction.
- Physical counts should be used to identify and correct discrepancies.

---

**Final Proposed Workflow**

1. Product is added to the catalogue and assigned a unique ID.
2. Product is associated with its Square catalogue entry.
3. Product arrives at a salon location and is recorded as incoming inventory.
4. Customer purchases are processed through Square.
5. Staff purchases are recorded using the discounted staff price.
6. Products taken for salon use are recorded as internal usage.
7. Every movement is logged with its location, and periodic physical counts correct any discrepancies.
