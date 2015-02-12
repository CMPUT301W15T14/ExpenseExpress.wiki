# Use Cases


|UC4.1|    |
|---|---|
|Use case name:| Store and remove multiple expense items
|Related User Stories:| [US04.01.01](user-stories#us040101) (Storing); [US04.07.01](user-stories#us040701) (Removing)
|Brief description:| Within a [claim](glossary#claim), store and remove one or more [expense](glossary#expense) items. In the claim model (ClaimModel.class), include a collection (ArrayList<ExpenseModel>) for adding and removing multiple expenses (each with fields corresponding to date, category, description, amount and currency unit, belonging to ExpenseModel).
|Triggering event:| Actor wants to add expense item(s) to a specific expense claim and give them values for date, category, description, amount and currency unit, and then remove the ones he/she didn't want to keep.
|Actors:| User, Author
|Preconditions:| A claim has been initialized already, without any expenses associated.
|Postconditions:| The collection of expenses (ArayList<ExpenseModel>) remain associated with the claim including new expenses that the user added, but without ones the user removed.
Basic Flow:|1. User focuses on one claim
||2. User clicks "New expense" button
||3. App delivers a dialog with fields that are optional for the user
||4. User completes the fields (doesn't have to fill them all)
||5. App initializes the expense with the completed fields and leaves the remaining fields empty
||6. Repeat 2-5 for multiple expenses
||7. User clicks "Delete" button for an expense
||8. App delivers confirmation dialog and user confirms
||9. App removes the expense from memory
Exception:|1. 
||2. 
Test Description| Test description
||Test action description
Test Source |[LINK](LINK) 
