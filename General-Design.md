The general design of MembershipReboot uses three main classes:
* UserAccount
* IUserAccountRepository
* UserAccountService

The UserAccount models the data needed to represent a user account and the associated identity information (username, password, claims, etc.). The IUserAccountRepository is an interface to abstract storage of UserAccount objects. The UserAccountService provides APIs to perform operations on UserAccounts. The UserAccountService depends on the IUserAccountRepository to perform the queries and persistence of UserAccount data. An application would then use the UserAccountService API to provide it with all the features MembershipReboot implements.

It is up to the application developer to decide what implementation to use for the IUserAccountRepository. It is also then up to the application developer to decide how to instantiate the UserAccountService for use in the application (dependency injection is a common approach).
