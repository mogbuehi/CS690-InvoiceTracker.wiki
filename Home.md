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
BR1: Create software that helps the client track projects, invoices and payments for work that he does for his freelance business.

# Use Case
* UC1: Track hours
   * Actor: Freelancer/end user
   * Flow: 1. User starts work 2. User enters client name 3. User enters start time 4. User does work 5. User enters end time. 6. System calculates time spent. 7. System stores data
   * Freq. of use: start and end of work
* UC2: Generate Invoice
   * Actor: Freelancer/end user
   * Flow: 1. User requests invoice 2. User enters name of client 3. All work for client is fetched from storage and output to user on screen
* UC3: Track payment status
   * Actor: Freelancer/end user
   * Flow: 1. User checks payment status 2. User enters is they have paid or not into system 3. System stores data