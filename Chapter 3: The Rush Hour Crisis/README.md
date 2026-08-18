## Chapter 3: The Rush Hour Crisis

**The Story:**
It is Sunday evening, 7:00 PM. This is the busiest time for FlashCart. Orders are flooding into the warehouse app on your phone. 

Your warehouse has 3 packers: Rahul, Priya, and Sunil. Their job is to take the items from the rack, put them in a paper bag, and hand them over to the delivery boys. 

Your manager runs up to you: "Chandrima! The customers are complaining that their 10-minute delivery is taking 30 minutes! The delivery boys are standing idle waiting for the packers. I need to know who is working fast and who is slow. Check the data, now!"

**Corporate Terms to Learn:**
*   **SLA (Service Level Agreement):** This is a promise. FlashCart promised customers a 10-minute delivery. If you break this promise, it is called an **SLA Breach**. 
*   **TAT (Turnaround Time):** The time taken to finish a job. If an order takes 5 minutes to pack, the TAT is 5 minutes.
*   **Productivity:** How much work an employee does in one hour. If Rahul packs 15 orders in 1 hour, his productivity is 15. If Priya packs 10 orders in 1 hour, her productivity is 10. Higher is better.

**Excel Skills to Learn: Division, AVERAGE, and IF (again!)**
*   **Division:** To find productivity, you divide Total Orders by Hours Worked. In Excel, the divide sign is a forward slash `/`. Example: `=B2/C2`
*   **AVERAGE:** This formula finds the middle value. Example: `=AVERAGE(D2:D4)`

**Your Task (The Explorer's Quest):**
Open a new blank Excel file. Copy the table below and paste it into Excel starting at cell A1.

| A | B | C |
| :--- | :--- | :--- |
| Employee Name | Total Orders Packed | Hours Worked |
| Rahul | 90 | 6 |
| Priya | 70 | 5 |
| Sunil | 120 | 8 |

**What you need to do in Excel:**
1. In cell D1, type the header: **Productivity (Orders/Hour)**
2. In cell D2, calculate Rahul's productivity. Type: `=B2/C2` and press Enter. 
3. Do the same for Priya (D3) and Sunil (D4). *(Hint: You can drag the green square down to copy the formula!)*
4. In cell B5, type: **Team Average**
5. In cell D5, type the AVERAGE formula to find the overall team productivity. Type: `=AVERAGE(D2:D4)` and press Enter.
6. Now, let's check who is performing well. The company target is **15 orders per hour**. 
7. In cell E1, type the header: **Performance**
8. In cell E2, write an IF formula to check if Rahul met the target. Type exactly this: `=IF(D2>=15, "Good", "Need Improvement")` and press Enter.
9. Drag the green square down to E4 to check Priya and Sunil.

**How to submit your result:**
Reply to me with the answers to these questions:
1. What is the Productivity (Orders/Hour) for Sunil?
2. What is the Team Average productivity?
3. According to the IF formula, whose performance is "Need Improvement"?

Once you reply, we will move to **Chapter 4: The Rotten Apples** where you will learn about Damaged goods, Returns, and the `SUMIFS` formula!
