The [MS documentation related to using the Claims](http://msdn.microsoft.com/en-us/library/hh873304.aspx) class states:

> Type represents the type of claim and is typically a URI. For example,
> the e-mail address claim is represented as
> http://schemas.microsoft.com/ws/2008/06/identity/claims/email.

The sample is taken from http://msdn.microsoft.com/en-us/library/microsoft.identitymodel.claims.claimtypes_members.aspx and can prove helpful in creating standardized ClaimTypes. 

But it also proves confusing in understanding what belongs in a claim and what doesn't. For example, the project's **CreateAccount **method creates an entity the old-fashioned way where the 'email' property is established without using the AddClaim method. What use case would lead to the Email being established by Claim?

Also....the MS document showing common claim types differentiate between _MobilPhone_,  and _OtherPhone_. By that pattern one would expect to see something like _BillingAddress_ and _ShippingAddress_ but there's only _StreetAddress_.

thx

