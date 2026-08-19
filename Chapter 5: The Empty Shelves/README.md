## Chapter 5: The Empty Shelves

**The Story:**
It is Monday morning. The FlashCast app is crashing because customers are trying to order umbrellas, but the app keeps rejecting them. 

Your manager Rohit is panicking. "Chandrima! We have zero stock of Yellow Umbrellas! Why didn't anyone tell me we were running low? Now we have to wait 3 days for the supplier to send more. We are losing sales every minute!"

You realize that tracking current stock is not enough. A good Warehouse Team Lead predicts the future. You need a system that alerts you *before* the shelf becomes empty. 

**Corporate Terms to Learn:**
*   **Reorder Point (ROP):** The magic number. When your stock falls below this number, you must call the supplier to send more stock immediately.
*   **Minimum Level (Min Level):** The absolute lowest stock you should ever have. This is emergency level.
*   **Maximum Level (Max Level):** The highest amount of stock you should keep. If you order too much, there is no space on the rack, and the company's money gets blocked in dead stock.
*   **Dead Stock:** Items sitting on the shelf for too long without being sold.

**Excel Skills to Learn: The VLOOKUP Formula**
`VLOOKUP` is like a phonebook. If you know a person's name, you can use VLOOKUP to find their phone number in a big list. 

In Excel, if you know an SKU ID, you can use `VLOOKUP` to automatically pull its Reorder Point from a master sheet.

The structure is: 
`=VLOOKUP(lookup_value, table_array, col_index_num, [range_lookup])`
*   **lookup_value:** What are you searching for? (The SKU ID)
*   **table_array:** Where is the master list? (Select the table)
*   **col_index_num:** Which column has the answer you want? (Type the column number)
*   **range_lookup:** Type `FALSE` (This means you want an exact match).

**Your Task (The Explorer's Quest):**
Open a new blank Excel file. You will create TWO tables. This is how real companies work—one master sheet for rules, and one daily sheet for actual stock.

**Table 1: Master Rules Sheet** (Paste this starting at cell A1)
| A | B | C |
| :--- | :--- | :--- |
| SKU ID | Item Name | Reorder Point |
| SKU101 | Red Umbrella | 20 |
| SKU102 | Blue Umbrella | 15 |
| SKU103 | Black Umbrella | 30 |
| SKU104 | Yellow Umbrella | 10 |
| SKU105 | Clear Umbrella | 25 |

**Table 2: Daily Stock Check** (Paste this starting at cell E1)
| E | F | G |
| :--- | :--- | :--- |
| SKU ID | Current Stock | Action to Take |
| SKU101 | 12 | ? |
| SKU102 | 40 | ? |
| SKU103 | 25 | ? |
| SKU104 | 5 | ? |
| SKU105 | 30 | ? |

**What you need to do in Excel:**
1. In cell G2, under "Action to Take", we will use VLOOKUP to check if we need to order more stock.
2. But first, let's practice VLOOKUP. In cell H1, type: **Test VLOOKUP**
3. In cell H2, type this formula exactly: `=VLOOKUP(E2, A2:C6, 3, FALSE)`
   *(This means: Look for the SKU in E2. Search in table A2 to C6. Bring back the answer from the 3rd column (Reorder Point). FALSE means exact match).)*
4. Drag the green square down from H2 to H6. Now you have the Reorder Point for all items next to your Current Stock!
5. Now, let's combine it with an IF formula! Go back to cell G2. We want Excel to say "Order Now" if Current Stock is less than the Reorder Point, and "Stock OK" if it is enough.
6. In cell G2, type exactly this: `=IF(F2 < VLOOKUP(E2, A2:C6, 3, FALSE), "Order Now", "Stock OK")`
7. Press Enter and drag the green square down to G6.

**How to submit your result:**
Reply to me with the answers to these questions:
1. In your VLOOKUP test (Column H), what was the Reorder Point for Yellow Umbrella (SKU104)?
2. Looking at your "Action to Take" column (Column G), which items need to be ordered immediately?

Once you reply, we will move to **Chapter 6: The Big Boss Meeting** where you will learn about MIS Reports, Pivot Tables, and KPIs! This is the final boss level!
