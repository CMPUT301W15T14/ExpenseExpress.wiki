# OOA -- Satisfactory (1/3)
  * The model, view, and controller classes are very nicely identified
  * smells mvcish
  * you are missing the relationship between the views and the controllers. How do the controllers know when to update the models? 
  * the getters and setters of the models clutter your UML and aren't important.
  * if the Expense has an aggregate relationship to Amount, then it should have multiple amount references (ArrayList). 
  * where is the database in the UML? 
  * the relationship between the login and the User is unclear. It says it has an arrayList of UserNames but then is linked to User. Also the model of the claim activity is just claims? But where do those claims come from? They should probably be part of a User. (I think using a Singleton pattern for the app user is a good idea here, and have that as the main model).
  * Claim says it has an ArrayList of Tags but there is no relationship shown.
  * I think a black diamond (composition) makes more sense for a lot of your white diamonds (aggregates). The difference is that this shows exclusive ownership.
  * the claimListController doesn't have functionality to actually edit an individual claim. Should it? - and if not then need another controller.
  * Is the Amount model class really necessary? Isn't that just part of Expense?

# Responding to Feedback -- Excellent (1/1)
  
# Summary -- (2/4)
  * I think some more planning and reworking of the UML is called for. Feel free to email me.