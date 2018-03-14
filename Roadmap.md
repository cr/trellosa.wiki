# Preparation
* Make config management a class

# Bugzilla integration
* Implement authentication (mostly done)
* Implement bug creation according to bug template

# Automatic bug generation
* Get a list of all Trello cards that do not have a security label
* Filter for those lists that are tied to a release to get rid of noise in other lists
* Semi-automated addition of bugs for "new" cards, asking the user for confirmation of each one.

# Trello improvements
* Figure out how to query "Security Notes" power-ups and how to fill it with the bug number, write code.

# Automatic update of Trello cards according bug state
* Implement setting / updating security labels on cards
* Set cards labels according to bug state