# How to use it against demo environment

## Configuring the client with demo environment specific parameters

```java
SmartIdClient client = new SmartIdClient();
client.setRelyingPartyUUID("00000000-0000-0000-0000-000000000000");
client.setRelyingPartyName("DEMO");
client.setHostUrl("https://sid.demo.sk.ee/smart-id-rp/v1/");
```

## Configuring the `AuthenticationResponseValidator`