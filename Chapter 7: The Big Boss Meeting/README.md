## Chapter 7: The Big Boss Meeting

**The Story:**
It is the end of the month. The Regional Head of FlashCart, Ms. Anjali, is visiting your Bangalore warehouse. 

She walks in wearing a sharp business suit. She doesn't have time to look at 500 rows of Excel data. She looks at you and says, "Chandrima, I heard you are doing a good job. But I am a busy woman. I don't want to see raw data. Give me a summary. Which supplier gives us the most goods? Which category of items are moving the fastest? Give me the big picture in one screen."

This "big picture" is called an MIS report. 

**Corporate Terms to Learn:**
*   **MIS (Management Information System):** A simple, clean report that big bosses look at to make decisions. It doesn't show every single order. It shows the totals and the trends.
*   **KPI (Key Performance Indicator):** The most important numbers. For a warehouse, KPIs are things like "Total Orders Delivered", "Stock Accuracy", and "Total Damaged Goods".
*   **Pivot Table:** The most powerful tool in Excel. It takes 1,000 rows of messy data and instantly groups them into a neat, small summary table. Managers love Pivot Tables.

**Excel Skills to Learn: Pivot Tables**
We are not going to write formulas for this. We are going to use Excel's buttons. 

Imagine you have a long list of goods coming into the warehouse from different suppliers. Instead of using `SUMIFS` for each supplier, a Pivot Table does it in 3 clicks!

**Your Task (The Explorer's Quest):**
Open a new blank Excel file. Copy the table below and paste it into Excel starting at cell A1.

| Date | Supplier | Category | Inward Qty |
| :--- | :--- | :--- | :--- |
| 01-Nov | Acme Corp | Umbrella | 50 |
| 01-Nov | Acme Corp | Raincoat | 20 |
| 02-Nov | Beta Trade | Umbrella | 80 |
| 02-Nov | Acme Corp | Umbrella | 30 |
| 03-Nov | Beta Trade | Raincoat | 40 |
| 03-Nov | Beta Trade | Umbrella | 60 |
| 04-Nov | Acme Corp | Raincoat | 10 |

**What you need to do in Excel (Follow these steps carefully):**
1. First, select your whole table. Click on cell **A1** and drag your mouse to cell **D8**.
2. Look at the top menu of Excel. Click on the **Insert** tab.
3. On the far left, click on **PivotTable**. 
4. A small box will pop up. It will say "Table/Range: $A$1:$D$8" (which is correct). 
5. Choose "New Worksheet" and click **OK**.
6. A new sheet will open. On the right side, you will see a panel called "PivotTable Fields".
7. Here is the magic: 
   * Click and drag the word **Supplier** into the box at the bottom that says **Rows**.
   * Click and drag the word **Category** into the **Rows** box too (right below Supplier).
   * Click and drag the word **Inward Qty** into the box that says **Values**.
8. Look at the left side of your screen. Excel has built a neat table for you! It shows how much each supplier delivered, broken down by category, with grand totals at the bottom.

**How to submit your result:**
Look at your new Pivot Table on the left side of your screen. Reply to me with the answers to these questions:
1. What is the **Grand Total** of all Inward Qty? (Look at the very bottom number).
2. What is the total Inward Qty for **Beta Trade**? 
3. According to the Pivot Table, how many **Umbrellas** did **Acme Corp** supply?

Once you reply, we will move to **Chapter 7: The Final Battle**. In Chapter 7, you will not learn any new Excel formulas. Instead, you will learn how to speak like a Corporate Leader, handle HR interview questions, and pass the job interview with flying colors!
