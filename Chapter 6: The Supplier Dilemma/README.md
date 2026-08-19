## Chapter 6: The Supplier Dilemma

**The Story:**
It is Tuesday afternoon. You are sitting in the FlashCart office and you get an email from the Purchase Manager. 

"Chandrima, we have a problem. We ordered umbrellas from 5 different suppliers. Some suppliers are delivering fast, but some are very slow. I need to know the **Lead Time** for each supplier so I know who to trust for our peak season. I have the PO (Purchase Order) list and the Supplier Master list. Can you match them?"

In the corporate world, data is often kept in different sheets. You need a way to connect them. 

**Corporate Terms to Learn:**
*   **PO (Purchase Order):** An official document sent to the supplier saying, "Please send us these items."
*   **Lead Time:** The total time taken by the supplier to deliver the goods after receiving the PO. If you order on Jan 1st and receive on Jan 5th, the Lead Time is 5 days. Shorter is better.
*   **Vendor Management:** Tracking how well your suppliers are performing.

**Excel Skills to Learn: The XLOOKUP Formula**
In Chapter 5, we learned `VLOOKUP`. `VLOOKUP` is an old formula. It has a big problem: it only searches from left to right. 

Modern companies use `XLOOKUP`. It is the superhero of lookup formulas. It can search left, right, up, or down. 

The structure is: 
`=XLOOKUP(lookup_value, lookup_array, return_array)`
*   **lookup_value:** What are you searching for? (The Supplier Name)
*   **lookup_array:** Where should Excel search for it? (The Supplier column in the master sheet)
*   **return_array:** What answer do you want back? (The Lead Time column in the master sheet)

**Your Task (The Explorer's Quest):**
Open a new blank Excel file. You will create TWO tables again. 

**Table 1: Supplier Master List** (Paste this starting at cell A1)
| A | B |
| :--- | :--- |
| Supplier Name | Lead Time (Days) |
| Acme Corp | 3 |
| Beta Trade | 7 |
| Gamma Industries | 2 |
| Delta Exports | 10 |
| Epsilon Goods | 5 |

**Table 2: Purchase Order (PO) Log** (Paste this starting at cell D1)
| D | E | F |
| :--- | :--- | :--- |
| PO Number | Supplier Name | Lead Time |
| PO-001 | Beta Trade | ? |
| PO-002 | Delta Exports | ? |
| PO-003 | Acme Corp | ? |
| PO-004 | Epsilon Goods | ? |
| PO-005 | Gamma Industries | ? |

**What you need to do in Excel:**
1. Go to cell **F2** (under the "Lead Time" header in the PO Log).
2. Type the XLOOKUP formula exactly like this: 
   `=XLOOKUP(E2, A2:A6, B2:B6)`
   *(This means: Look for the supplier name in E2. Search for it in the range A2 to A6. Bring back the answer from the range B2 to B6).*
3. Press Enter. Excel will automatically bring the Lead Time for Beta Trade!
4. Drag the small green square down from F2 to F6 to fill in the lead times for all the POs.

**How to submit your result:**
Reply to me with the answers to these questions:
1. What is the Lead Time for **Delta Exports** (PO-002)?
2. Which supplier has the shortest Lead Time (meaning they are the fastest)?

Once you reply, we will finally enter **Chapter 7: The Final Battle (The Interview)**! I will ask you the 3 HR questions, and you will answer them using everything you have learned.
