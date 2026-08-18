## Chapter 2: The Mystery of the Missing Stock

**The Story:**
It is Day 2 at FlashCart. You get a message from the App team: "Chandrima, a customer tried to order a Red Umbrella, but the app showed 'Out of Stock'. But your yesterday's report said we have 80 units in Closing Stock!"

You rush to the warehouse floor. You ask the picker team to count the Red Umbrellas on the racks. They count and say: "There are only 75 units here, boss."

Five umbrellas are missing! This is a big problem in the corporate world. If the app shows wrong stock, customers get angry, and the company loses money. 

**Corporate Terms to Learn:**
*   **System Stock:** What the computer/software (like Tally, Busy, or the App) says you have. (Example: 80)
*   **Physical Stock:** What is actually sitting on the warehouse racks. (Example: 75)
*   **Variance:** The difference between System and Physical. (Example: 5 units missing)
*   **Stock Accuracy:** A percentage that shows how correct your system is. If you have 100 items in the system but only 90 on the shelf, your accuracy is 90%. High accuracy is very important for Zepto or Amazon.

Why does this happen? Items get damaged, stolen, or put in the wrong box by mistake. 

**Excel Skills to Learn: The IF Formula**
In Excel, the `IF` formula is like a smart guard. It asks a question, and gives one answer if it is TRUE, and another answer if it is FALSE.
The structure is: `=IF(logical_test, value_if_true, value_if_false)`

Example: `=IF(A1=B1, "Match", "Mismatch")`
If A1 and B1 are the same, Excel prints "Match". If they are different, it prints "Mismatch".

**Your Task (The Explorer's Quest):**
Open a new blank Excel file. Copy the table below and paste it into Excel starting at cell A1.

| SKU ID | Item Name | System Stock | Physical Stock |
| :--- | :--- | :--- | :--- |
| SKU101 | Red Umbrella | 80 | 75 |
| SKU102 | Blue Umbrella | 35 | 35 |
| SKU103 | Black Umbrella | 80 | 78 |
| SKU104 | Yellow Umbrella | 5 | 5 |
| SKU105 | Clear Umbrella | 30 | 25 |
| SKU106 | Green Umbrella | 60 | 60 |
| SKU107 | Pink Umbrella | 15 | 10 |

**What you need to do in Excel:**
1. In Column E (cell E1), type the header: **Variance**
2. In cell E2, calculate the variance. Type: `=C2-D2` and press Enter. (System Stock minus Physical Stock). Drag it down to E8.
3. In Column F (cell F1), type the header: **Status**
4. In cell F2, write the IF formula to find out if the stock is correct or not. Type exactly this: `=IF(C2=D2, "Match", "Mismatch")` and press Enter. 
5. Drag the small green square down to F8 to check all items.
6. Now, let's use the COUNTIF formula. In cell E9, type: **Total Mismatches**
7. In cell F9, type this formula: `=COUNTIF(F2:F8, "Mismatch")` (This counts how many times the word "Mismatch" appears in your Status column).

**How to submit your result:**
Reply to me with the answers to these questions:
1. What is the Variance for "Pink Umbrella" (SKU107)?
2. How many "Mismatch" items are there in total (what number did the COUNTIF formula give you)?

Once you reply, we will move to **Chapter 3: The Rush Hour Crisis** where you will learn about TAT, SLA, and tracking Team Productivity!
