MembershipReboot stores passwords hashed. More specifically is uses the [PBKDF2](https://en.wikipedia.org/wiki/PBKDF2) hashing algorithm provides by the [Rfc2898DeriveBytes](http://msdn.microsoft.com/en-us/library/system.security.cryptography.rfc2898derivebytes.aspx) in .NET.

The hashing iteration count defaults to the [OWASP recommended](https://www.owasp.org/index.php/Password_Storage_Cheat_Sheet) value and is determined dynamically (since it's based upon the year). This means this value must be stored per-account, so different users might have a different values.

If desired, the iteration count can be set explicitly either on the SecuritySettings.PasswordHashingIterationCount property on in the config file:

    <membershipReboot passwordHashingIterationCount="0" />

Any value less than or equal to 0 will be treated as the dynamically determined default.
