Welcome to the CS690-InvoiceTracker wiki!

# Scenario: A Day in the Life of Ryan

**Morning**

Ryan sips his coffee while checking his emails. A client has just paid for a recent project, but Ryan realizes he doesn’t remember how much they owed him or if they paid in full. “Did I invoice them correctly?” he wonders, scrolling through past emails to check.
 
**Late Morning**

While working on a new project, Ryan gets a message from another client asking for a receipt. “I’ll send it later,” he thinks, but then remembers he said the same thing last week to someone else and forgot. “I need a better way to manage invoices and payments,” he mutters.
 
**Lunch**

Over lunch, Ryan chats with a fellow freelancer, who mentions they track their work hours and send invoices automatically. “I wish I had a simple system for that,” Ryan thinks. He usually calculates hours manually and sometimes forgets to charge for extra work.

**Afternoon**

Ryan starts planning his finances for the month but struggles to estimate how much he’ll earn. Some clients still owe him money, but he hasn’t followed up in weeks. “I need to track outstanding payments so I don’t lose income,” he realizes.
 
**Evening**

At the end of the day, Ryan reflects on how much he loves freelancing but feels stressed by the business side of things. “If I had a tool to track projects, invoices, and payments, I’d feel so much more in control,” he resolves.

***
# Business Requirement
## BR1
Create software that helps the client track projects, invoices and payments for work that he does for his freelance business.

## UC1
**Actor:** Freelancer

**Goal:** Track hours, generate invoice, and track payment status

**Freq of use:** when working on project (could be daily, dependent on freelancer)

**Flow:**
1. User start work
2. User enters their client's name
3. User enters start time
4. User does work on the project
5. User enters end time
6. User enters hourly rate for project
7. System calculates time spent and money owed based on hourly rate
8. User asks for invoice
9. User enters name of client
10. System collects all hours worked for that client
11. System calculates money owed based on hourly rate
12. System displays simple report with hours worked and total money owed. 
13. User checks payment status of invoice (Paid "Y" or "N")
14. User enters if user has paid ("Y" or "N")
15. Data is stored (text file)

### Functional and Non-Functional Requirements
* FR1: [FR1 link](https://github.com/mogbuehi/CS690-InvoiceTracker/issues/1)
* FR2: [FR2 Link](https://github.com/mogbuehi/CS690-InvoiceTracker/issues/2)
* FR3: [FR3 Link](https://github.com/mogbuehi/CS690-InvoiceTracker/issues/3)
* FR4: [FR4 Link](https://github.com/mogbuehi/CS690-InvoiceTracker/issues/4)
* FR5: [FR5 Link](https://github.com/mogbuehi/CS690-InvoiceTracker/issues/5)
* FR6: [FR6 Link](https://github.com/mogbuehi/CS690-InvoiceTracker/issues/6)
* FR7: [FR7 Link](https://github.com/mogbuehi/CS690-InvoiceTracker/issues/7)
* FR8: [FR8 Link](https://github.com/mogbuehi/CS690-InvoiceTracker/issues/8)
* FR9: [FR9 Link](https://github.com/mogbuehi/CS690-InvoiceTracker/issues/9)
* NFR1: [NFR1 Link](https://github.com/mogbuehi/CS690-InvoiceTracker/issues/10)

# Constraints
Use of C# (.NET ver. 8)
User Interface shall be a Console project
