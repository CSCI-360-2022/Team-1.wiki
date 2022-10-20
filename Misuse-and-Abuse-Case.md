# Abuse Case
## Buying all tickets for resale
### Scope
College of Charleston Ticketing System
### Level
Misuse of core functionality
### Primary user
Scalper/ticket reseller
### Stakeholders
Potential customers who want tickets, investors , system maintainers 
### Preconditions
* Tickets for sale
* Tickets are limited
### Guarantee
The abuser is able to purchase all or almost all available stock for a ticket before many other people have had an opportunity to
### Main success scenario
After attempting to purchase tickets in a large quantity, especially towards the beginning of the tickets availability, the abuser is blocked from going through with the transaction and is informed that they are only able to purchase a limited amount of tickets and thus the translation cannot proceed
### Extensions
The user is buying many tickets for a large group of people
### Special Requirements
Tickets have to be available, recently purchasable, and in demand 
## Operation: checkDemand(id)
### Cross Reference
Abuse case: purchasing all or most of a tickets stock
### Preconditions
Ticket must be purchasable
### Post conditions
* The ticket is checked if its a high seller or if its brand new and if it is the user is unable to purchase requested amount
* If neither is true the requested amount is deemed fine to purchase and the user is not aware that the procedure even occurred


# Misuse Case 
### Accidental Purchase of a Ticket
### Scope
College of Charleston Secure Ticketing System Level: Misuse of a necessary function
### Primary Actor
Actual User of the Secure Ticketing System Stakeholder: The Account Owner 
### Preconditions 
* The user has to be logged in 
* The user has to clicked on (some) event’s details

### Success (Failure) Guarantee
The user is searching through the offered events at the College of Charleston. Whether it is the event they were planning to purchase tickets for (but not ready to purchase them just yet), or a completely random event, the user misclicks/slips/or something of similar action and accidentally selects ‘Purchase’ for an event they were not prepared to purchase a ticket for.
### Main Success Scenario
The user comes to the point where they have clicked ‘Purchase’ on an event they were not meaning to purchase a ticket for. Thinking they have already purchased the ticket, the system luckily has implemented a purchase confirmation step before actual purchase of the ticket. So, instead of the ticket being automatically purchased (or even added to the cart if we get to that point), the system displays a message that says, “Are you sure you want to purchase a ticket for ________?” with the options yes or no. Now, the user can simply select ‘no’ and not have to worry about accidentally purchasing a ticket they did not want.
Special Requirement: The option to purchase the ticket has to be present (So, there has to be remaining inventory for the accidental purchase to even think about occurring)
### Frequency of Occurrence
Hopefully never. 
## Operation: confirmPurchase(id)
### Cross Reference
Misuse Case- Accidental Purchase of a Ticket
### Preconditions
User must have already selected to purchase a ticket for some event 
### Post-Conditions: 
* A confirmation option is sent to the UI of the user 
*  The user selects whether or not they confirm the purchase of their ticket 
**  If Yes: purchase(id) 
**  Else: cancel purchase(id) 
## Operation: cancelPurchase(id)
### Cross Reference
Misuse Case- Accidental Purchase of a Ticket
### Preconditions
User must have already selected to purchase a ticket for some event 
### Post-Conditions: 
* A confirmation option is sent to the UI of the user 
* The user selects no 
* The purchase of the ticket is canceled. 
