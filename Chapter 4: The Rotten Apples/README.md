## Chapter 4: The Rotten Apples

**The Story:**
It is Friday morning. The quality control team catches you near the packing area. 

"Chandrima," they say, "we have a problem. Yesterday, it rained heavily in Bangalore, and some water leaked into the warehouse. Some umbrellas got damaged. Also, customers returned a few umbrellas because they didn't like the color. We need to separate the good stock from the bad stock, or we will send bad products to new customers!"

You realize that not everything in the warehouse is perfect. You need to track what is damaged and what is returned by customers.

**Corporate Terms to Learn:**
*   **Damaged / Expired:** Stock that is broken, spoiled, or cannot be sold anymore. This is a loss for the company.
*   **Returns:** Items that were sent to the customer, but they sent them back. Sometimes these can be checked and sold again, sometimes they are damaged.
*   **Aging Stock:** How long an item has been sitting in the warehouse. If an item sits for 30 days, it is "aging." In modern companies like Zepto or Amazon, fast-moving items should not age more than a few days!

**Excel Skills to Learn: The SUMIFS Formula**
In Chapter 2, we used `COUNTIF` to count how many times a word appeared. 
Now, we will use `SUMIFS`. This formula adds up numbers **only if certain conditions are met**. 

Think of it like a smart calculator. You tell it: "Add the quantities, but ONLY if the SKU is Red Umbrella AND the status is Damaged."

The structure is: 
`=SUMIFS(Sum_Range, Criteria_Range1, Criteria1, Criteria_Range2, Criteria2)`
*   **Sum_Range:** The column with the numbers you want to add (Quantity).
*   **Criteria_Range1:** The column to check for condition 1 (SKU ID).
*   **Criteria1:** What you are looking for in condition 1 ("SKU101").
*   **Criteria_Range2:** The column to check for condition 2 (Status).
*   **Criteria2:** What you are looking for in condition 2 ("Damaged").

**Your Task (The Explorer's Quest):**
Open a new blank Excel file. Copy the table below and paste it into Excel starting at cell A1. This is your warehouse log for today.

| A | B | C | D |
| :--- | :--- | :--- | :--- |
| Date | SKU ID | Status | Quantity |
| 01-Oct | SKU101 | Damaged | 5 |
| 01-Oct | SKU102 | Returned | 2 |
| 02-Oct | SKU101 | Damaged | 3 |
| 02-Oct | SKU101 | Good | 50 |
| 02-Oct | SKU102 | Damaged | 4 |
| 03-Oct | SKU101 | Returned | 1 |

**What you need to do in Excel:**
1. Let's find out how many **Red Umbrellas (SKU101)** are **Damaged**. 
2. In cell F1, type: **Total Damaged Red Umbrellas**
3. In cell G1, write the SUMIFS formula. Type exactly this: 
   `=SUMIFS(D2:D7, B2:B7, "SKU101", C2:C7, "Damaged")`
   *(This means: Sum the Quantity (D), where SKU is SKU101 (B), and Status is Damaged (C))*
4. Press Enter. 
5. Now, let's find out how many **Blue Umbrellas (SKU102)** were **Returned** by customers.
6. In cell F2, type: **Total Returned Blue Umbrellas**
7. In cell G2, write the SUMIFS formula for this. (Hint: Change the SKU to "SKU102" and the Status to "Returned").

**How to submit your result:**
Reply to me with the answers to these questions:
1. What is the Total Damaged Red Umbrellas (result of the first formula)?
2. What is the Total Returned Blue Umbrellas (result of the second formula)?

Once you reply, we will move to **Chapter 5: The Empty Shelves** where you will learn about Reorder points, Min/Max levels, and the `XLOOKUP` formula!
