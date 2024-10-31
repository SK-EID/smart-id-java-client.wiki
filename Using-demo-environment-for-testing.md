## How to use it against demo environment

1) Configuring the client with demo environment specific parameters

```java
SmartIdClient client = new SmartIdClient();
client.setRelyingPartyUUID("00000000-0000-0000-0000-000000000000");
client.setRelyingPartyName("DEMO");
client.setHostUrl("https://sid.demo.sk.ee/smart-id-rp/v2/");
```

2) Configuring the `AuthenticationResponseValidator`

When using demo environment, the certificates originate from test certificate chain. The `AuthenticationResponseValidator` verifies if the certificate in the authentication response is issued by one of the configured trusted CA certificates. By default `AuthenticationResponseValidator` is configured with live CA certificates, so when using demo environment it should be configured with test CA certificates in order for the authentication validation to succeed.

Currently all Smart-ID test certificates are issued by **TEST SK ID Solutions EID-NQ 2021E** and **TEST SK ID Solutions EID-Q 2024E** CA certificates. These certificates should be added to `AuthenticationResponseValidator`.
They are obtainable from [here](https://www.sk.ee/Repositoorium/SK-sertifikaadid/sertifikaadid-testimiseks). 

Example of adding a test CA certificate to `AuthenticationResponseValidator`:

```java
Path certificatePath = Paths.get("path/to/certificate");
byte[] certificateBytes = Files.readAllBytes(certificatePath);

AuthenticationResponseValidator validator = new AuthenticationResponseValidator();
validator.clearTrustedCACertificates();
validator.addTrustedCACertificate(certificateBytes);
```

3) There is also possibility to replace **trusted_certificates.jks** with keystore containing TEST certificates, obtainable from [here](https://github.com/SK-EID/smart-id-java-client/blob/master/src/test/resources/trusted_certificates.jks)