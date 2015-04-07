# Refactoring using JDeodorant:

## God Class:
The God Class utility recommended extracting parameters from the Claim class. Since this is a primary class that handles a majority of the ExpenseExpress functionality, we decided to ignore the recommendations.

## Long Method:
The Long Method utility also recommended the Extract method. A majority of the flags occured due to our CustomAdapter classes that implement Holder types for formatting ListView's. This lead to large methods since it required representing data from our Claim class, which was also considered a God Class. 
Another common field that was flagged for being a long method, were situations where we called Mode.get() in order to determine which form of operations(Approver, Claimant, or Offline modes...) to conduct. Since the functionality within these if-else clauses changed case-by-case, there is no 'better' way to refactor any of these methods.

## Type Checking:
The Type Checking utility returned no errors.

## Feature Envy: 
The Feature Envy utility recommened Moving Methods on all  of our controllers. This is most likely because our controllers manipulate their respective model classes. Since these methods are required in order to maintain MVC, we did not apply any of the recommended refactoring methods. There would be no way of moving these methods without breaking our Activities.



[REFACTORED COMMIT](https://github.com/CMPUT301W15T14/ExpenseExpress/commit/9c33488335cbfe1c3e8df36cb8a093c88eb2f788)
