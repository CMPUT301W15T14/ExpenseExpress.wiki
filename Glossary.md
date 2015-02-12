# A

### Approver
Someone who evaluates **Expense Claims** completed by **Claimants**, comments on and approves or rejects them.
# 


# C

### Category
An **Expense Item**'s classification. The following is the list of possible categories within scope for this app.
- Air fare
- Ground transport
- Vehicle rental
- Private automobile
- Fuel
- Parking
- Registration
- Accommodation
- Meal
- Supplies

(This is specified by [User Story 04.02.01](User-Stories#us040201))

### Claim
(also known as **Claim Item** and **Expense Claim**)
A request for reimbursement for work-related travel costs, written by a **Claimant** for an **Approver**.
A Claim has:
- A list of **Expense Items**
- A list of destinations with an optional associated reason for each destination
- A starting date for travel
- A tally for each **Curency** involved

(This is specified by [User Story 02.02.01](User-Stories#us020101))

### Claim Item
(See [**Claim**](#claim))

### Claimant
Someone who seeks reimbursement for work-related travel costs by filling out **Expense Claim(s)** and uploading them to an **Approver**.

### Currency
(also known as **Currency Unit**)
A specific form of money. The following is a list of possible Currencies within scope for this app:
- CAD
- USD
- EUR
- GBP
- CHF
- JPY
- CNY

(This is specified by [User Story 04.03.01](User-Stories#us040301))

### Currency Unit
(See [**Currency**](#currency))



# E

###  Expense
(also known as **Expense Item**)
A specific cost incurred during travel for a work-related trip, such as air fare.
An Expense has the following:
- A **Category**
- A date the cost was incurred
- The cost amount with a specified **Currency**
- A description
- An optional photographed receipt

(This is specified by [User Story 04.01.01](User-Stories#us040101))


###  Expense Claim
(See [**Claim**](#claim))



### Expense Item
(See [**Expense**](#expense))

# P
### Push
(Specifically relating to [User Story 09.01.01](User-Stories#us090101))

Upload the **Claims** (with their corresponding **Expenses** from the app to the server, from where an **Approver** or the **Claimant** can retrieve it. Pushing is done automatically by the app, and when it cannot be done (when the user is offline), the user will still be able to record and view information.
