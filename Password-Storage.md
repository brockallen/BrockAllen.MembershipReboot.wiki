MembershipReboot stores passwords hashed. More specifically is uses the [PBKDF2](https://en.wikipedia.org/wiki/PBKDF2) hashing algorithm provides by the Rfc2898DeriveBytes in .NET.

The iteration count defaults to the [OWASP recommended](https://www.owasp.org/index.php/Password_Storage_Cheat_Sheet) value and is determined dynamically (since it's based upon the year). This value can be set explicitly either on the SecuritySettings.PasswordHashingIterationCount property on in the config file:

<configuration>
  <configSections>
    <section name="membershipReboot" type="BrockAllen.MembershipReboot.SecuritySettings, BrockAllen.MembershipReboot" />
  </configSections>

  <membershipReboot passwordHashingIterationCount="0" />
</configuration>

Any value less than or equal to 0 will be treated as 1000.