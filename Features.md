## **Gateway**
&nbsp;&nbsp; The feature provides a convenient way to initialize the Bybit API client in your application. With the provided code snippet, you can easily set up the client for both mainnet and testnet environments. The initialization process includes configuring credentials, specifying the environment (testnet or live), and setting the base URLs for mainnet and testnet gateways.

```csharp
var client = new BybitRestClient();
client.Options.Credentials = new ByBitCredentials(key, secret);
client.Options.Environment = useTestnet == true ? BybitEnvironment.Testnet : BybitEnvironment.Live;
client.Options.MainnetBaseURL = "https://mainnet.yourgateway/api";
client.Options.TestnetBaseURL = "https://testnet.yourgateway/api";
```
&nbsp;&nbsp; Note: Your API requests will be sent to the Bybit mainnet site (https://api.bybit.com) or the testnet site (https://api-testnet.bybit.com) based on the specified environment during initialization.