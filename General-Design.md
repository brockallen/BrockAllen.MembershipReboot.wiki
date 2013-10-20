The general design of MembershipReboot uses three main classes:
* UserAccount
* UserAccountService
* IUserAccountRepository

The UserAccount models the data needed to represent a user account and the associated identity information. The IUserAccountRepository is an interface to abstract storage of UserAccount objects. The UserAccountService provides APIs to perform operations on UserAccounts. The UserAccountService depends on the IUserAccountRepository to perform the queries and persistence of UserAccount data. An application would then use the UserAccountService API to provide it with all the features MembershipReboot implements.

