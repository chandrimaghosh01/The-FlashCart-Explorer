# Chapter 1 - The First Day Chaos

**The Story:**
You walk into the FlashCart Dark Store in Koramangala, Bangalore. A dark store is a small warehouse that only delivers to nearby customers. Your manager, Rohit, hands you a messy sheet of paper. 

"Chandrima," he says, "Yesterday was a disaster. We received goods from suppliers, and we sent goods out for delivery. But I have no idea what our final stock is. I need you to calculate our Closing Stock for today."

**Corporate Terms to Learn:**
*   **Inbound (Inward):** Goods coming INTO the warehouse (from suppliers).
*   **Outbound (Outward):** Goods going OUT of the warehouse (to customers).
*   **Opening Stock:** The number of items you had at the start of the day.
*   **Closing Stock:** The number of items you have at the end of the day.
*   **SKU (Stock Keeping Unit):** A specific item. For example, a Red Umbrella is one SKU, a Blue Umbrella is another SKU.

**The Math (Very Simple):**
Closing Stock = Opening Stock + Inbound - Outbound.

**Excel Skills to Learn: Basic Formatting and SUM**
You don't need complex formulas yet. You just need to add (+) and subtract (-). In Excel, every formula starts with an equals sign `=`.

**Your Task (The Explorer's Quest):**
Open a blank Excel file on your computer. Copy the table below and paste it into Excel (starting from cell A1). 

| SKU ID | Item Name | Opening Stock | Inward (Inbound) | Outward (Outbound) |
| :--- | :--- | :--- | :--- | :--- |
| SKU101 | Red Umbrella | 50 | 20 | 40 |
| SKU102 | Blue Umbrella | 80 | 10 | 55 |
| SKU103 | Black Umbrella | 120 | 50 | 90 |
| SKU104 | Yellow Umbrella | 30 | 0 | 25 |
| SKU105 | Clear Umbrella | 60 | 40 | 70 |

**What you need to do in Excel:**
1. In Column F (cell F1), type the header: **Closing Stock**
2. In cell F2, type this formula: `=C2+D2-E2` and press Enter. (This means Opening + Inward - Outward).
3. Drag the small green square at the bottom-right of cell F2 down to F6 to calculate the closing stock for all items.
4. In cell D7, type: **Total Inward** and in cell E7, type: **Total Outward**.
5. In cell D8, use the SUM formula to find the total inward. Type: `=SUM(D2:D6)`
6. In cell E8, use the SUM formula to find the total outward. Type: `=SUM(E2:E6)`

**How to submit your result:**
Once you do this in your Excel file, reply to me with the answers to these two questions:
1. What is the Closing Stock for "Black Umbrella" (SKU103)?
2. What is the Total Outward (sum of all outward)?
