# Gotchas — cash-flow-snapshot

These are the mistakes that make a cash-flow snapshot wrong. Check each one before you deliver.

## 1. Counting revenue as cash

A sale is not cash. An invoice sent is not cash. Cash is money in the bank.

- Money in counts only when it arrives in the account.
- Use the due date (and, if you know it, the customer's actual payment behaviour — "they usually pay 10 days late").
- If a customer is late, do not assume they will pay on time next time.

## 2. Counting a credit-card balance as cash

A credit card is not a bank account. Its balance is money you owe.

- Do not add a credit-card balance to starting cash.
- Credit-card spending is an outflow when the card is paid, not when the purchase is made.
- If the user pays the card in full each month, the outflow is the monthly payment.
- If they carry a balance, the outflow is the minimum/actual payment plus interest — and the interest is a cost, not a timing difference.

## 3. Counting an undrawn credit line as cash

A credit line you have not drawn is not cash. It is borrowing capacity.

- Do not add it to starting cash.
- Note it separately: "Available credit: $X (undrawn)."
- Do not assume the lender will let you draw it when you need it — check the terms.

## 4. Treating a loan draw as income

When a business draws a loan, cash goes up — but it is not revenue, and it has to be repaid.

- Show a loan draw as a separate inflow line ("Loan draw — $X") and show the repayments as outflows.
- Do not let a loan draw hide a burn problem. Show the snapshot with and without the draw if the draw is what keeps cash positive.

## 5. Forgetting owner's draws and tax payments

These are the two outflows owners most often forget.

- **Owner's draw / salary**: if the owner takes money out regularly, it is an outflow. If they take it irregularly, use the average.
- **Tax payments**: income tax, sales tax / VAT, payroll taxes. Use the actual payment dates, not the period they relate to. A quarterly tax payment can be the largest outflow in a quarter.

## 6. Mixing cash and profit

Profit (accrual) and cash are different. A profitable business can run out of cash; a loss-making business can have cash.

- Do not use profit-and-loss figures as money in/out.
- Depreciation, amortisation, and other non-cash items are not outflows.
- An unpaid invoice is revenue on a P&L but not cash.

## 7. Assuming all invoices will be paid on time

They will not all be paid on time.

- If a customer has paid late before, assume they will again.
- If one invoice is more than 25% of inflows, show the snapshot with and without it (see SKILL.md, Failure modes).
- Ask the user: "Which of these invoices are you least sure about?" and mark those.

## 8. Ignoring timing — payroll and rent in the same week

Cash problems are usually timing problems, not total problems.

- Check each week: does a low-inflow week coincide with payroll, rent, or a loan payment?
- Highlight the week where cash is lowest, even if the 13-week total looks fine.

## 9. Forgetting subscriptions and small recurring payments

Small payments add up, and they are easy to miss.

- Ask for bank/credit-card statements if the user is unsure.
- Include every recurring payment, however small. A $49/month tool is $637 over 13 weeks.

## 10. Presenting an estimate as a fact

Every number in a snapshot is actual, committed, or estimated. Say which.

- Actual: from a bank statement or accounting system, as of a stated date.
- Committed: a signed contract, a payroll run, a loan schedule.
- Estimated: everything else — and say what the estimate is based on.
- If you do not know, say "unknown" — do not fill the gap with a guess.
