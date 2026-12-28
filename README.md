# TRAINING LAB: Taxi, Uber, Lyft and Delivery Taxes in Excel (Québec, Canada, 2026)

> **This is a training lab file. It is for practice only.**
> There is no guarantee that it works, that it is complete, or that it is correct.
> Do not use it for real tax returns, real money or real decisions.
> You use it at your own risk. The author accepts no responsibility for any result, error or loss.

I share this sample file to show my work and my skills in Excel. It is not a product and it is not for sale.

These are the files of the video course "Tax with Excel", for taxi, Uber, Lyft and delivery drivers. In the course, we build one Excel file from a white page, in simple English.

**Jobs in the file:** Taxi, Uber, Lyft, Uber Eats, DoorDash, Skip, Instacart, and 4 empty places for other companies.

## [Download the finished file](../../releases/latest/download/TRAINING-LAB-ONLY-My-Driver-Year-2026.xlsx)

It has an invented year inside, so you see how the file works.

## [Download the empty file](../../releases/latest/download/TRAINING-LAB-ONLY-My-Driver-Year-2026-Empty.xlsx)

It is the same file, without the invented year. You type your own practice numbers.

The check boxes need Excel for Microsoft 365.

## [Read the manual, with pictures](MANUAL.md)

[![The page My jobs of the training lab file in Microsoft Excel](images/01-my-jobs.png)](MANUAL.md)

## The project

One driver can have many jobs in the same year: a taxi, Uber, Lyft and deliveries. At the end of the year, the driver asks three questions:

1. How much GST and QST do I still pay?
2. What is my net income?
3. How much money do I keep for the government?

One Excel workbook answers the three questions. It also gives the numbers for the lines of the tax forms.

- **Two ways to use each job.** One total: you know the number of the year, and you type it one time. List: you type each week, day or trip, and Excel adds the lines.
- **19 pages.** You type in the yellow cells only. Grey means "not needed".
- **More than 12,000 formulas.** No macros.
- **One sentence tells you what to do now.** Green means OK. Red means: check something.
- **The rates of 2026 are on one page**, with the official source beside them.
- **Tested with official examples** of Revenu Québec.

## How the money moves in the file

```mermaid
flowchart LR
  J[My jobs] --> P[One page for each job]
  P --> T[Tax per job]
  L[Expense list] --> E[Expenses and car]
  R[Rates 2026] --> T
  R --> K[Money to keep]
  T --> G[For the government]
  E --> G
  T --> K
  E --> K
  G --> H[How to file free]
```

## Videos

The course has 28 videos in simple English. [Open the playlist on YouTube](https://www.youtube.com/playlist?list=PLfEzR5yJFcIM).

One new video opens every day at 3:00 PM (Montréal time), from December 27, 2026 to January 23, 2027. Before its date, a link shows "private video".

| Video | Subject | Opens on |
|---|---|---|
| 1 | [Taxi Driver GST and QST in Excel](https://youtu.be/rkOc-vIlfiI) | Dec 27, 2026 |
| 2 | [Quick Method GST and QST in Excel](https://youtu.be/0oPbNKbexuA) | Dec 28, 2026 |
| 3 | [Excel Check Boxes and IF Messages](https://youtu.be/wMVQTwHe2xc) | Dec 29, 2026 |
| 4 | [Taxi Income in Excel with SUMIFS](https://youtu.be/MikS5ewvEt8) | Dec 30, 2026 |
| 5 | [Taxi Driver Expenses in Excel](https://youtu.be/F1-nx7vz-E0) | Dec 31, 2026 |
| 6 | [Mileage and Car Expenses in Excel](https://youtu.be/qLIoXNnmiIE) | Jan 1, 2027 |
| 7 | [CCA on a Taxi in Excel, Class 16](https://youtu.be/EJsz-9poFlA) | Jan 2, 2027 |
| 8 | [First Year of a Taxi: CCA and GST Back](https://youtu.be/Fd2MBP6geLw) | Jan 3, 2027 |
| 9 | [T2125 for a Taxi Driver in Excel](https://youtu.be/VXAKF56mK2s) | Jan 4, 2027 |
| 10 | [TP-80 and Taxi Dues in Excel](https://youtu.be/j_HW0Nhu38E) | Jan 5, 2027 |
| 11 | [How Much Tax to Save: QPP and QPIP](https://youtu.be/6x4SZVuxuuQ) | Jan 6, 2027 |
| 12 | [Income Tax Brackets in Excel](https://youtu.be/doVcjkJVJvw) | Jan 7, 2027 |
| 13 | [Find Mistakes in Excel with COUNTIF](https://youtu.be/dmzojQD2qPw) | Jan 8, 2027 |
| 14 | [I Started This Year: CCA and Instalments](https://youtu.be/xTTBdEUefbI) | Jan 9, 2027 |
| 15 | [Uber Driver GST and QST in Excel](https://youtu.be/JTS8kv6huLo) | Jan 10, 2027 |
| 16 | [Taxi and Uber on One GST/QST Return](https://youtu.be/qq1Zkr2i_3E) | Jan 11, 2027 |
| 17 | [Lyft Driver GST and QST in Excel](https://youtu.be/80hk8M8pQ-A) | Jan 12, 2027 |
| 18 | [Uber Eats Taxes: GST on Deliveries](https://youtu.be/xbYD8N1e2rA) | Jan 13, 2027 |
| 19 | [Uber and Uber Eats: Two T2125 Forms](https://youtu.be/fzTifq-Xy5Q) | Jan 14, 2027 |
| 20 | [The $30,000 GST Limit for Deliveries](https://youtu.be/8ebZRBVOtIc) | Jan 15, 2027 |
| 21 | [DoorDash Taxes: the Tax Is Inside](https://youtu.be/T1tBJsOR0fM) | Jan 16, 2027 |
| 22 | [Skip and Instacart Taxes in Excel](https://youtu.be/CW6hynSqSDI) | Jan 17, 2027 |
| 23 | [Quick Method: Yes or No?](https://youtu.be/D9ujiTkPBXg) | Jan 18, 2027 |
| 24 | [CCA Class 10, 10.1 or 16 for My Car?](https://youtu.be/TJmeiEB85jc) | Jan 19, 2027 |
| 25 | [CCA 30% on a Car, Price Limit 2026](https://youtu.be/3BRYmfrSnaA) | Jan 20, 2027 |
| 26 | [Leased Car, Car Loan or Bike](https://youtu.be/Q1kbytFydNw) | Jan 21, 2027 |
| 27 | [Excel Home Page with Links](https://youtu.be/3B12ArTOGwI) | Jan 22, 2027 |
| 28 | [File the Return and Lock the Excel](https://youtu.be/Ne4i-SSq1C4) | Jan 23, 2027 |

## Files

| File | What it is |
|---|---|
| `TRAINING-LAB-ONLY-My-Driver-Year-2026.xlsx` | The finished workbook, with an invented year |
| `TRAINING-LAB-ONLY-My-Driver-Year-2026-Empty.xlsx` | The same workbook, empty |
| `MANUAL.md` | The manual, page by page, with pictures |
| `images` | The pictures of the manual |

The workbook that we build in the videos has the same calculations. Some texts and some lines are different.

## No advice, no warranty

- The file is given "as is", without any warranty, express or implied. See the [LICENSE](LICENSE) (MIT).
- It is not tax, legal or accounting advice. The author is not your accountant.
- The rates and rules are for tax year 2026. They were read in December 2026. Rules and rates change, and the file is not updated for you. For your own taxes, use the official websites of Revenu Québec and the Canada Revenue Agency, or ask a professional.
- The file works with the Quick Method only, or for a driver who is not registered for GST and QST.
- No help or support is promised.
- The driver and all the numbers are invented.
- This course is independent. It has no link with Uber, Lyft, DoorDash, Skip, Instacart, Microsoft, Revenu Québec or the Canada Revenue Agency. Their names belong to their owners.
- Pictures of Microsoft Excel are used with permission from Microsoft.
