## **Gateway**
The feature provides a convenient way to initialize the Bybit API client in your application. With the provided code snippet, you can easily set up the client for both mainnet, demo and testnet environments.
```csharp
var client = new BybitRestClient();
client.Options.Credentials = new ByBitCredentials(key, secret);
client.Options.BaseURL = "https://mainnet.yourgateway/api";
```

## **Environments**

### **Demo**
```csharp
var client = new BybitRestClient();
client.Options.Credentials = new ByBitCredentials(key, secret);
client.Options.Environment = BybitEnvironment.Demo;
```

### **Testnet**
```csharp
var client = new BybitRestClient();
client.Options.Credentials = new ByBitCredentials(key, secret);
client.Options.Environment = BybitEnvironment.Testnet;
```