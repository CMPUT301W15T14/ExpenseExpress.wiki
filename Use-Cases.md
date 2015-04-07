# Use Cases

|UC 1|    |
|---|---|
|Use case name:| Create Expense Claim
Related User Stories:| [US01.01.01](user-stories#us010101)
|| [US01.02.01](user-stories#us010201)
|Brief description:| Allow the claimant to create a new expense claim. The claim must include the claim name, a starting and ending date of travel, locations of travel, and reasons for travel.
|Triggering event:| Claimant wants to create a new Expense Claim.
|Actors:| Claimant(User)
|Preconditions:| Press "Create New Claim"
|Postconditions:| Press "Finish Creating Claim"
Basic Flow:|1. User presses "Create New Claim" button
||2. User fills in all blanks (claim name, a starting and ending date of travel, locations of travel, and reasons for travel)
||3. User presses "Finish Creating Claim" button
Exception:|1. if data entry incomplete
Test Description| put's data into claim and tests to see if claim outputs the same data
Test Source | [TestClaimModel](https://github.com/CMPUT301W15T14/ExpenseExpress/blob/master/src/team14/expenseexpress/test/TestClaimModel.java) 



|UC 2|    |
|---|---|
|Use case name:|View Expense Claim and its Details 
Related User Stories:| [US01.03.01](user-stories#us010301)
|Brief description:|Allows claimant to select an existing expense claim to view its details
|Triggering event:|When the claimant selects an expense claim 
|Actors:|claimant
|Preconditions:|There is an existing expense claim 
|Postconditions:|data is outputted to screen in view
Basic Flow:|1. Claimant start at the main screen
||2. Claimant selects an expense claim
||3. Goes to the summary screen containing the claim's details  
|Exception:|N/A 
|Test Description| Tests to see if claim data is output and is same as input
|Test Source:| [ClaimViewTest](https://github.com/CMPUT301W15T14/ExpenseExpress/blob/master/JUnit%20Tests/ClaimViewTest.java)



|UC 3|    |
|---|---|
|Use case name:| Edit expense claim
Related User Stories:| [US01.02.01](user-stories#us010201)
|| [US01.04.01](user-stories#us010401)
||[US01.05.01](user-stories#us010501)
|Brief description:| User can access claim edit screen from edit button only when allowed to do so.
|Triggering event:| User wants to edit claim
|Actors:| Claiment(User)
|Preconditions:|1. User presses "Edit Claim Button"
||2. claim exists
||3. Claim is editable
|Postconditions:| User presses "Finish Editing Claim" button
|Basic Flow:|1. User presses "Edit Claim Button
||2. User inputs data, replacing old data
||3. User presses "Finish Editing Claim" button
|Exception:|1. Data input(s) left blank
Test Description| Test presses button so see if it works. It should only work if claim is editable
Test Source | [TestClaimModel](https://github.com/CMPUT301W15T14/ExpenseExpress/blob/master/src/team14/expenseexpress/test/TestClaimModel.java) 


|UC 4|    |
|---|---|
|Use case name:| Delete Expense Claim
Related User Stories:| [US01.02.01](user-stories#us010201)
|| [US01.04.01](user-stories#us010401)
|| [US01.05.01](user-stories#us010501)
|Brief description:| User can delete specified claim if Claim is editable
|Triggering event:| User wants to delete Claim 
|Actors:| Claimant(User)
|Preconditions:| 1.Claim exists
||2. User presses "Delete Claim" Button
|Postconditions:| Claim is deleted
|Basic Flow:|1. User presses delete item button
||2. Item is deleted
|Exception:|N/A
Test Description| Tests to see if delete button works when claim isn't editable as well as if claim is actually removed when delete button is Editable
Test Source | [TestClaimModel](https://github.com/CMPUT301W15T14/ExpenseExpress/blob/master/src/team14/expenseexpress/test/TestClaimModel.java) 



|UC 5|    |
|---|---|
|Use case name:| User Data Kept
Related User Stories:| [US01.06.01](user-stories#us010601)
|Brief description:| When user closes app, data input should be saved
|Triggering event:| User closes app
|Actors:| Claimant(User)
|Preconditions:| App has data saved to it
|Postconditions:| App keeps data saved to it upon start-up
|Basic Flow:|1. User closes app
||2. User opens app to find that nothing is lost
|Exception:|N/A
|Test Description| Tests to see if data remains in the system upon app close and re-open
|Test Source | [TestDataSaved](https://github.com/CMPUT301W15T14/ExpenseExpress/blob/master/src/team14/expenseexpress/test/TestDataSaved.java)

|UC 6|    |
|---|---|
|Use case name:| List Expense Claims
Related User Stories:| [US02.01.01](user-stories#us020101)
|| [US02.02.01](user-stories#us020201)
|Brief description:| Allow the Claimant to view all expense claims ordered by starting date of travel, and in order from most recent to oldest.
|Triggering event:| Claimant wants to view a list of all expense claims.
|Actors:| Claimant
|Preconditions:| A claim must exist.
|Postconditions:| System must display a list of ordered expense claims.
Basic Flow:|1. User opens the application.
||2. System loads list of all claims related to user.
||3. System displays claims, ordered by start date, and newest to oldest.
Exception:|1. "Claim does not exist"
||1.1 System initiates user to create a new claim. 
Test Description| Test visibility of the claim list.
|| Test adding/removing claims to the list.
|| Test the proper ordering of claims in the list.
Test Source |[ListExpenseClaimsTest](https://github.com/CMPUT301W15T14/ExpenseExpress/blob/master/JUnit%20Tests/ListExpenseClaimsTest.java) 



|UC 7|     |
|---|---| 
|User Case Name:|Give Tags to Expense Claim 
|Related User Stories:|[US03.01.01](user-stories#us030101)
|Brief description:|Allows the user to give tags to their expense claims
|Triggering event:|When the user creates a new or edit expense claims
|Actors:|Claimant
|Precondition:|User must create a expense claim or already have one created to add tags.
|Postcondition:|After adding tags, the tags will be displayed under the expense claim.
Basic Flow:|1. The user starts at maim page that shows a list of expense items
||2. create a expense claim or select an existing expense claim
||3. User select add tags when creating an expense claim or editing an existing one
||4. return to the main page
||5. The user can see a list of expense claim and the tags below each claim
Exception:|1. "Claim does not exist"
||1.1 System initiates user to create a new claim.
Test Descriptions:|Add tags into the tag list in the claim model class and then return the list to see if the tags were added properly.
Test Source | [TestClaimModel](https://github.com/CMPUT301W15T14/ExpenseExpress/blob/master/src/team14/expenseexpress/test/TestClaimModel.java) 




|UC 8|    |
|---|---| 
|User Case Name:|Manage Tags
|Related User Stories:|[US03.02.01](user-stories#us030201)
|Brief description:|Allows the user to manage their tags. For example listing the available tags, adding a tag, renaming a tag, and deleting a tag.
|Triggering event:|User chooses the manage tag option on the main page.
|Actors:|Claimant
|Precondition:|N/A
|Postcondition:|System shows the list of tags
Basic Flow:|1. User starts at the main page
||2. Press the manage tags button at the bottom
||3. Goes to the manage tags page, which shows a list of tags
||4. There user can add, delete, or rename tags
||5. Return to main page
|Exception:|N/A
Test Descriptions:|Add a tag into a arraylist called tags and return that tag to see if it was added properly
||Rename that tag and return it again to see if it was renamed
||Delete that tag and check if the list is empty or not
Test Source:|[TestClaimModel] (https://github.com/CMPUT301W15T14/ExpenseExpress/blob/master/src/team14/expenseexpress/test/TestClaimTagModel.java)



|UC 9|     |
|---|---|
|User Case Name:|Filter Expense Claim by Tags
|Related User Stories:|[US03.03.01](user-stories#us030301)
|Brief description:|Allows the user to filter the expense claims by tags
|Triggering event:|User choose filter by tags on the top bar on the main page
|Participating Actors:|Claimant
|Precondition:|There are existing tags
|Postcondition:|System filter the expense claims by tags
Basic Flow:|1. User starts at the main page
||2. Press the filter by option on the top bar
||3. Shows a list of tags the user can check off 
||4. return to the main page and displays the list of expense claims filtered by checked tags
Exception:|1. "tag does not exist"
||1.1 System initiates user manage tags
Test Descriptions:|Add a tag into a arraylist called tags. Using that tag return all expense claims with the same tag in its tag list.
Test Source | [TestClaimModel](https://github.com/CMPUT301W15T14/ExpenseExpress/blob/master/src/team14/expenseexpress/test/TestClaimModel.java) 



|UC 10|    |
|---|---|
|Use case name:| Adding/initializing and remove multiple expense items
|Related User Stories:| [US04.01.01](user-stories#us040101) (Adding/initializing); [US04.07.01](user-stories#us040701) (Removing); [US04.08.01](user-stories#us040801) (Navigation)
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
Exception:| 1. Claim does not exist
|| 1.1 System initiates user to create a new claim.
Test Description| Tests adding multiple expenses
|| Tests Removing multiple expenses
|| Tests Setting fields for multiple expenses when initializing them
Test Source |[TestExpenseModel](https://github.com/CMPUT301W15T14/ExpenseExpress/blob/master/src/team14/expenseexpress/test/TestExpenseModel.java) 



|UC 11|    |
|---|---|
|Use case name:| Expense Category
|Related User Stories| [US04.02.01](user-stories#us040201) (Category); [US04.06.01](user-stories#us040601) (Editing fields in general)
|Brief description:| From a preset list of [categories](glossary#category), namely air fare, ground transport, vehicle rental, private automobile, fuel, parking, registration, accommodation, meal, and supplies, an expense item will be associated with one of them.
|Triggering event:| Actor wants to specify the category of an expense item from a preset list.
|Actors:| User, Author
|Preconditions:| An expense item has been initialized already
|Postconditions:| The expense item's category matches one from the preset list
Basic Flow:|1. User taps on the category field
||2. App delivers a dialog showing the list of choices as specified by US04.02.01
||3. User chooses a category from the list
||4. App saves that category for the expense
Exception:|1. No expense items associated with claim
||1.1. Open dialog to create new expense claim
Test Description| Tests whether category is properly set
|| Tests the predefined list of category's existence
Test Source |[TestExpenseModel](https://github.com/CMPUT301W15T14/ExpenseExpress/blob/master/src/team14/expenseexpress/test/TestExpenseModel.java) 

|UC 12|    |
|---|---|
|Use case name:| Expense Item's Currency Unit
|Related User Story:| [US04.03.01](user-stories#us040301) (Currency); [US04.06.01](user-stories#us040601) (Editing fields in general)
|Brief description:| From a preset list of [currencies](glossary#currency) (CAD, USD, EUR, GBP, CHF, JPY, or CNY), an expense item will be associated with one of them.
|Triggering event:| Actor wants to specify the currency of an expense item from a preset list.
|Actors:| User, Author
|Preconditions:| An expense item has been initialized already.
|Postconditions:| The expense item's currency unit matches one from the preset list that the user picked.
Basic Flow:|1. User taps on the currency field
||2. App delivers a dialog showing the list of choices as specified by US04.03.01
||3. User chooses a currency from the list
||4. App saves that currency for the expense
Exception:|1. No expense items associated with claim
||1.1. Open dialog to create new expense claim
Test Description| Tests whether currency is properly set
|| Tests the predefined list of currency's existence
Test Source |[TestExpenseModel](https://github.com/CMPUT301W15T14/ExpenseExpress/blob/master/src/team14/expenseexpress/test/TestExpenseModel.java) 

|UC 13|    |
|---|---|
|Use case name:| Flag an Expense Item with an Incompleteness Indicator
|Related User Story:| [US04.04.01](user-stories#us040401)
|Brief description:| An expense item is flaggable as incomplete which can be undone by the Actor. The completeness of the item fields do no affect this ability.
|Triggering event:| Actor wants to indicate an expense item as incomplete regardless of the completeness of its fields.
|Actors:| User, Author
|Preconditions:| An expense item has been initialized already
|Postconditions:| The expense item is flagged with an incompleteness indicator (if the flag isn't undone by the user)
Basic Flow:|1. User taps the Flag button for a specific expense
||2. App flags the expense as incomplete
||3. User taps the same button
||4. App removes the incomplete flag
Exception:|1. No expense items associated with claim
||1.1. Open dialog to create new expense claim
Test Description| Tests raising and removing the flag
Test Source |[TestExpenseModel](https://github.com/CMPUT301W15T14/ExpenseExpress/blob/master/src/team14/expenseexpress/test/TestExpenseModel.java) 

|UC 14|    |
|---|---|
|Use case name:| View Expense Item and its Details
|Related User Stories:| [US04.05.01](user-stories#us040501)
|Brief description:| From a list of expense items inside a particular expense claim, an expense item is selected and its details given to the user.
|Triggering event:| User wants to view an expense item and its details.
|Actors:| User, Author
|Preconditions:| An expense item has been initialized already
|Postconditions:| Nothing has changed in the data models
Basic Flow:|1. User selects an expense item
||2. App delivers its details
Exception:|1. No expense items associated with claim
||1.1. Open dialog to create new expense claim
Test Description| Tests getting the detail fields after they have been initialized
Test Source |[ViewEditExpenseTest](https://github.com/CMPUT301W15T14/ExpenseExpress/blob/master/JUnit%20Tests/ViewEditExpenseTest.java) 

|UC 15|    |
|---|---|
|Use case name:| Edit Expense Items
|Related User Stories:| [US04.06.01](user-stories#us040601)
|Brief description:| Edit an expense item and its fields, when the status of its parent expense claim is _In Progress_ or _Returned_.
|Triggering event:| Actor wants to edit an expense item while changes are allowed.
|Actors:| User, Author
|Preconditions:| An expense item has been initialized already and the status of its parent expense claim is either _In Progress_ or _Returned_.
|Postconditions:| The expense item has its fields changed as per the wishes of the Actor.
Basic Flow:|1. User taps one of the expense item's fields other than category and currency (that is, date, amount, or description).
||2. App delivers dialog corresponding to the field
||3. User inputs new information to update the field
||4. App updates the field
Exception:|1. Status is not _In Progess_ or _Returned_.
||1.1. User shouldn't have been allowed to open a dialog to edit the fields
Test Description| Tests setting the fields of an expense properly after they are initialized to the intial values the user gave
Test Source |[TestExpenseModel](https://github.com/CMPUT301W15T14/ExpenseExpress/blob/master/src/team14/expenseexpress/test/TestExpenseModel.java) 

|UC 16|    |
|---|---|
|Use case name:|List Expense Items
|Related User Stories:| [US05.01.01](user-stories#us050101)
|Brief description:| Claimant can list all the expense items for a expense claim.
|Triggering event:| Claimant selects the expense that had been claimed.
|Actors:|Claimant
|Preconditions:| Claimant has to add expenses first.The expenses will show in order of entry.
|Postconditions:| List all the expenses details(category, the textual description, amount spent, unit of currency) on the date picked by the claimant.show wheather thiere is A photographic receipt added into the list and also indicates the claim status(complete or incomplete).
Basic Flow:|1. Claimant click on a claim in claimlist.
||2. If there are expense items exist, show their datails by the order of entry.
Exception:|1. No expense items in the claimed date range.
Test Description| 1. Provide some of expenses with different dates <br> 2.Provide a date range for a claim. <br> 3.Check which of those expenses are in that date range <br> 4.Dispaly all the details to claimnat(category, the textual description, amount spent, unit of currency). <br> 5. If any information is missing, show status as incomplete otherwise it will show compelete and show if there is a photo receipt is attached.
|
Test Source |[ListExpenseItemTest](https://github.com/CMPUT301W15T14/ExpenseExpress/blob/master/JUnit%20Tests/ListExpenseItemsTest.java) 

|UC 17|    |
|---|---|
|Use case name:|Take and Attach a Receipt under 65536 bytes to an Expense Item
|Related User Stories:| [US06.01.01](user-stories#us060101)(Take and Attach); [US06.01.01](user-stories#us060401)(Receipt under 65536) 
|Brief description:| Claimant can add a photograph of a receipt to an editable expense item.
|Triggering event:| User click on add photo button.
|Actors:|Claimant
|Preconditions:|  Claimant has claim an expense or claiming an expense.
|Postconditions:|  An photograph of a receipt is added to an expense.
Basic Flow:|1. When adding or editing an expense, click "add receipt" on menu.
||2. It will show 2 options:1, take a photo. 2,choose from album.
Exception:|1. No camera detected or Receipt over 65536 bytes
||2. No photo in album.
Test Description| 1.Take or choose a photo and add it to an expense. 
|
Test Source |[TestExpenseModel](https://github.com/CMPUT301W15T14/ExpenseExpress/blob/master/src/team14/expenseexpress/test/TestExpenseModel.java) 



|UC 18|    |
|---|---|
|Use case name:|View Receipt for an Expense Item
|Related User Stories:| [US06.02.01](user-stories#us060201)
|Brief description:| Claimant can view the picture that attached to the expense.
|Triggering event:| User click on "see receipt" button.
|Actors:|Claimant
|Preconditions:| Claimant has added a picture to an expense.
|Postconditions:|The picture added to this expense will show after claimant click "see attach" button.
Basic Flow:|1. When viewing an expense item,if there is a photo receipt exist. 
||2. Click on the photo to zoom in and view it.
||3. Click again it will zoom out and go back to the expense view page.
Exception:|1. No photo exist in the expense.
Test Description| 1. Click on photo receipt will zoom in it. <br> 3. Click on again it will zoom out.
|
Test Source |N/A



|UC 19|    |
|---|---|
|Use case name:|Edit Receipt for a Expense Item
|Related User Stories:| [US06.03.01](user-stories#us060301)
|Brief description:| Claimant can edit the picture add to the expense.
|Triggering event:| when claimant wants to delete receipt photo.
|Actors:|Claimant
|Preconditions:| Claimant had added a picture to an expense.
|Postconditions:| The picture added to this expense will delete after claimant click "delete receipt" button.
Basic Flow:|1. when editing an expense click on "delete receipt" button.
Exception:|2. No photo receipt.
Test Description| 1. Click "delete receipt" button, it shows a message "receipt has been deleted".The photo will not be shown. 
|
Test Source |[EditExpenseTest](https://github.com/CMPUT301W15T14/ExpenseExpress/blob/master/JUnit%20Tests/EditExpenseTest.java) 



|UC 20|     |
|---|---|
|User Case Name:|Submit a Claim for Approval
|Related User Stories:| [US07.01.01](user-stories#us070101)(submit claim); [US07.02.01](user-stories#us070201)(Visual warning)
|Brief description:|Allows the user to submit an expense claim for approval
|Triggering event:|When the user selects an expense claim and then chooses submit on the claim summary page
|Actors:|Claimant
|Precondition:|There is a completed existing claim
|Postcondition:|System shows that the claim is submitted by changing its status to submitted.
Basic Flow:|1. User starts at the main page
||2. User selects a expense claim
||3. Goes to the claim summary page
||4. User presses the submit button on the bottom
||5. Return to the main page and the selected claim shows that the claim status is submitted
Exception:|1. Visual warning if claimant submits an incomplete expense claim
||1.1. Goes to the edit expense claim page
Test Descriptions:|create a expense claim
||try to submit an incomplete expense claim and check to see if it is allowed
||complete the expense claim and submit it. Return the status to check to see if it is submitted
||try to edit the claim and see if it allows the user to do it
Test Source:|[TestServerConnectivity](https://github.com/CMPUT301W15T14/ExpenseExpress/blob/master/src/team14/expenseexpress/test/TestServerConnectivity.java)



|UC 21|     |
|---|---|
|User Case Name:|Returned Expense Claim
|Related User Stories:| [US07.03.01](user-stories#us070301)(returned claim); [US07.05.01](user-stories#us070501)(approver's name and comments)
|Brief description:|Returns a submitted expense claim that was not approved
|Triggering event:|When the approver does not approve of the submitted claim
|Actors:|claimant
|Precondition:|A submitted claim
|Postcondition:|The claim is returned and shows the status returned 
Basic Flow:|1. User starts at the main page
||2. User selects a expense claim and submits it
||3. Approver does not approve it and returns it
||4. The returned expense claim shows on the main page with the status returned
||5. The user can check the approver's name and their comments by checking the claim summary page
Exception:|1. No submitted claims
||1.1. Goes to the claim list page
Test Descriptions:|Create a expense claim and submit it
||Return the expense claim and change its status to returned. Return the status and see if it is the status returned
||Attempt to edit the expense claim and then return the expense claim to see if it has changed
Test Source:|[TestStatusModel](https://github.com/CMPUT301W15T14/ExpenseExpress/blob/master/src/team14/expenseexpress/test/TestStatusModel.java)



|UC 22|     |
|---|---|
|User Case Name:|Approved Expense Claims
|Related User Stories:| [US07.04.01](user-stories#us070401)(approved Claims); [US07.05.01](user-stories#us070501)(approver's name and comments)
|Brief description:|Change the status of an approved expense claim to approved
|Triggering event:|When the approver approves a submitted expense list
|Actors:|claimant
|Precondition:|A submitted claim
|Postcondition:|The claim is approved and shows the status approved
Basic Flow:|1. User starts at the main page
||2. User selects a expense claim and submits it
||3. Approver approves of the submitted claim
||4. The claim shows the status approved on the main page
||5. The user can check the approver's name and their comments by checking the claim summary page
Exception:|1. No submitted claims
||1.1. Goes to the claim list page
Test Descriptions:|Create a expense claim and submit it
||Change the status of the submitted expense claim to approved. Return the status and check if it is approved
||try to edit the claim and see if it allows the user to do it
Test Source:|[TestStatusModel](https://github.com/CMPUT301W15T14/ExpenseExpress/blob/master/src/team14/expenseexpress/test/TestStatusModel.java)



|UC 23|    |
|---|---|
|Use case name:| List Expense Claims for Approver
Related User Stories:| [US08.01.01](user-stories#us080101)
|| [US08.02.01](user-stories#us080201)
|Brief description:| Allow the Approver to view all [Submitted](Glossary#submitted) expense claims ordered by starting date of travel, and in order from most recent to oldest. The list will include information regarding each claims starting date of travel, destination(s) of travel, claim status, total currency amounts, the claimants name, and also any approver name.
|Triggering event:| Approver wants to view a list of submitted expense claims.
|Actors:| [Approver](Glossary#approver)(User)
|Preconditions:| A claim must exist.
|Postconditions:| System must display a list of ordered expense claims.
Basic Flow:|1. User opens the application.
||2. System loads list of all claims related to user.
||3. System displays claims, ordered by start date, and newest to oldest.
Exception:|1. "Claim does not exist"
||2.1 System warns user of unavailable claims. 
Test Description| Test visibility of the claim list.
|| Test updating of the claims list.
|| Test the proper ordering of claims in the list.
Test Source |[ViewClaimListTest](https://github.com/CMPUT301W15T14/ExpenseExpress/blob/master/src/team14/expenseexpress/test/ViewClaimListTest.java) 



|UC 24|    |
|---|---|
|Use case name:| Expense Claim Summary for Approver
Related User Stories:| [US08.03.01](user-stories#us080301)
|Brief description:| Allow the Approver to view the summary of a submitted expense claim.
|Triggering event:| Approver wants to view a submitted expense claim.
|Actors:| [Approver](Glossary#approver)(User)
|Preconditions:| Claimant must submit a claim for further approval.
|Postconditions:| System must display the summary of the desired expense claim.
Basic Flow:|1. User invokes UC 23
||2. User selects an expense claim from the list.
||3. User selects option to view summary.
||4. System loads information related to the claim.
||5. System displays all details of the selected claim. 
Test Description| Check information contained within summary activity.
Test Source |[ViewClaimTest](https://github.com/CMPUT301W15T14/ExpenseExpress/blob/master/src/team14/expenseexpress/test/ViewClaimTest.java) 



|UC 25|    |
|---|---|
|Use case name:| List Expenses of Claim for Approver
Related User Stories:| [US08.04.01](user-stories#us080401)
|Brief description:| Allow the Approver to view a list of all expenses related to claim, ordered by entry. The list will include information regarding each expenses date of occurence, the category, the textual decription, amount spent, unit of currency, and an indication of photographic receipt.
|Triggering event:| Approver wants to view all expenses related to a specific claim.
|Actors:| [Approver](Glossary#approver)(User)
|Preconditions:| Claimant must submit a claim for further approval.
|Postconditions:| System must display a list of ordered expenses.
Basic Flow:|1. User invokes UC 23
||2. User selects an expense claim from the list.
||3. User selects option to view related expenses.
||4. System loads related expenses.
||5. System displays displays expenses, ordered by entry.
Exception:|1. "Claim does not exist"
||1.1 System initiates user to make a new expense. 
Test Description| Test visibility of the expense list.
|| Test updating of the expense list.
|| Test the proper ordering of expenses in the list.
Test Source |[ViewExpenseItemTest](https://github.com/CMPUT301W15T14/ExpenseExpress/blob/master/src/team14/expenseexpress/test/ViewExpenseItemListTest.java) 



|UC 26|    |
|---|---|
|Use case name:| View Attached Receipt for Approver
Related User Stories:| [US08.05.01](user-stories#us080501)
|Brief description:| Allow the Approver to view the photographic receipt attached to an expense.
|Triggering event:| Approver wants to view an attached receipt.
|Actors:| [Approver](Glossary#approver)(User)
|Preconditions:| An expense must have an attached receipt(indicator displayed from UC 8.3)
|Postconditions:| System must display the attached photographic receipt.
Basic Flow:|1. User invokes UC 25
||2. User selects an expense from the list.
||3. User selects the option to view the attached photographic receipt.
||4. System loads the receipt.
||5. System displays the receipt.
Exception:|1. Receipt image must be under 64kB.
Test Source | N/A



|UC 27|    |
|---|---|
|Use case name:| Approve/Return Claim
Related User Stories:| [US08.06.01](user-stories#us080601)
|| [US08.07.01](user-stories#us080701)
|| [US08.08.01](user-stories#us080801)
|Brief description:| Allow the Approver to add a comment to an expense claim and to [Approve](Glossary#approved)/[Return](Glossary#returned) the claim.
|Triggering event:| Approver wants to Approve/Return an expense claim while adding additional comments.
|Actors:| [Approver](Glossary#approver)(User)
|Preconditions:| Claim must be [Submitted](Glossary#submitted).
|Postconditions:| Claim will be Approved/Returned to the Claimant.
Basic Flow:|1. User invokes UC 23
||2. User selects an expense claim from the list.
||3. User selects the option to approve/return the claim.
||4. System initiates a dialog text box in order to attach comments.
||5. User requests to save and complete transaction.
||6. System saves comments and claims new status.
||7. System returns claim to Claimant/Accountant.
Test Description| Test whether claim updates.
|| Test whether Approvers claim list updates properly.
|| Check attached comments.
Test Source |[TestApproverModel](https://github.com/CMPUT301W15T14/ExpenseExpress/blob/master/src/team14/expenseexpress/test/TestApproverModel.java) 



|UC 29|    |
|---|---|
|Use case name:| Offline Work on Expense Claims
Related User Stories:| [US09.01.01](user-stories#us090101)
|Brief description:| Claimant can edit or add expense claims and items while not connected to a Internet and push application and expense information online once get connectivity.
|Triggering event:| while offline, the expense can be edit but not pushed. Once it goes online, all edited expense will be pushed up to date.
|Actors:|Claimant
|Preconditions:| No Internet access.
|Postconditions:| Claimant can add and edit expense claim and items.
Basic Flow:|1.While offline click edit expense or add expense.
Exception:|1.None 
Test Description| 1.Setup a expense.
||2. Edit it while offline.
||3. Edit it while online.
|
Test Source |[OfflineTest](https://github.com/CMPUT301W15T14/ExpenseExpress/blob/master/JUnit%20Tests/OffLineTest.java)

# New Use Cases for the new requirements
|UC 30|    |
|---|---|
|Use case name:| Set Home Geolocation
Related User Stories:| [US10.01.01](User-Stories#us100101-added-2015-03-23)
|| [US10.02.01](User-Stories#us100201-added-2015-03-23)
|Brief description:| Claimant can set their home location via GPS or manually using a map
|Triggering event:| Claimant want to set their home geolocation
|Actors:|Claimant
|Preconditions:| N/A
|Postconditions:| Claimant set location
Basic Flow:|1. Click set geolocation
           |2. 
Exception:|1.None 
Test Description|
Test Source |[OfflineTest](https://github.com/CMPUT301W15T14/ExpenseExpress/blob/master/JUnit%20Tests/OffLineTest.java)

|UC 31|    |
|---|---|
|Use case name:| View Geolocation
Related User Stories:| [US10.03.01](User-Stories#us100301-added-2015-03-23)
|Brief description:| Claimant can view any set or attached geolocation using a map
|Triggering event:| Claimant wants to view geolocation
|Actors:|Claimant
|Preconditions:| N/A
|Postconditions:| Claimant set location
Basic Flow:|1. Long Click on a claim then select details
           |2. Click view geolocation on the claim's details page
Exception:|1.None 
Test Description|
Test Source |[OfflineTest](https://github.com/CMPUT301W15T14/ExpenseExpress/blob/master/JUnit%20Tests/OffLineTest.java)


|UC 32|    |
|---|---|
|Use case name:| Attach Geolocation to Destination
Related User Stories:| [US01.07.01](user-stories#us010701)
|Brief description:| User can attach a geolocation to destination via GPS or map
|Triggering event:| User add new destination
|Actors:| Claimant(User)
|Preconditions:| Create a Claim
|Postconditions:| Destination has a geolocation
|Basic Flow:|1. User click edit claim
||2. User then click add destination
||3. User can pick whether to use GPS or a map to attach geolocation to the destination
|Exception:|Place Does not Exists
|Test Description| 
|Test Source | N/A



|UC 33|    |
|---|---|
|Use case name:| Color code claim by distance away from home location
Related User Stories:| [US02.03.01](user-stories#us020301)
|Brief description:| Claims will be color coded to let the user know each claims rough distance from home location
|Triggering event:| When a claim is created and shows on the claim list
|Actors:| Claimant(User)
|Preconditions:| There are existing Claim
|Postconditions:| each claim is color coded
|Basic Flow:|1. User add a claim with all the fields completed
||2. User goes to the claim list page and see color coded claims
|Exception:|N/A
|Test Description| 
|Test Source | N/A



|UC 34|    |
|---|---|
|Use case name:| Expense item geolocation
Related User Stories:| [US04.09.01](user-stories#us040901)
|Brief description:| Optionally attach a geolocation to an expense item
|Triggering event:| User add an expense item
|Actors:| Claimant(User)
|Preconditions:| There is a existing claim
|Postconditions:| Expense item has a geolocation
|Basic Flow:|1. User add a claim with all the fields completed
||2. User add a expense item
||3. User has the option to add geolocation via GPS or by Map
|Exception:|Place does not exist
|Test Description| 
|Test Source | N/A



|UC 35|    |
|---|---|
|Use case name:| Approver Restrictions
Related User Stories:| [US08.09.01](user-stories#us080901)
|Brief description:| A Approver cannot approve or return their own claims
|Triggering event:| Approver wants to return or approve a claim
|Actors:| Approver
|Preconditions:| approver returns or approve their own claims
|Postconditions:| gives a warning to the approver saying not allowed
|Basic Flow:|1. apporver selects a claim
||2. approver submits claim
||3. if claim was made by the approver then warn the approver
|Exception:|
|Test Description| 
|Test Source | N/A                    