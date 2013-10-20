MembershipReboot models the data that is to persisted with a UserAccount class. This class has several properties and a few collections of child objects.

To persist these objects, a repository interface called IUserAccountRepository was deigned. It's used to manage the storage of UserAccount objects, their properties and child collections.
