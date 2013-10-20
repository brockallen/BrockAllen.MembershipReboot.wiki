The UserAccount is claims-aware. This means it allows the storage of additional identity data in the forms of [Claims](http://msdn.microsoft.com/en-us/library/system.identitymodel.claims.claim.aspx). The UserAccount has APIs to add and remove claims to its claims collection. Once you've modified the claims collection, then it will be necessary to call the Update API on the UserAccountService.

If using the AuthenticationService from MembershipReboot, when the user logs in any claims in the UserAccount claims collection will be used to populate the ClaimsIdentity that models the authenticated user.

