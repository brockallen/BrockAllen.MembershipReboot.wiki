MembershipReboot allows for flexible store for the user account data. There is an EntityFramework project that implements the appropriate persistence interface. To use this implementation, simply use the DefaultUserAccountRepository class as the constructor parameter to the UserAccountService. 

The DefaultUserAccountRepository requires a connection string in the configuration file with the name "MembershipReboot". Here is an example that uses SQL Server Compact for the database (but any other EF compatible provider can be used):

    <connectionStrings>
      <add name="MembershipReboot" 
           connectionString="Data Source=|DataDirectory|MembershipReboot.sdf" 
           providerName="System.Data.SqlServerCe.4.0" />
    </connectionStrings>
