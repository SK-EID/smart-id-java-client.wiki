# How to use it
Here are examples of authenticating and creating signature with Smart-ID Java client

# Example of authentication

```java
// client setup
SmartIdClient client = new SmartIdClient();
client.setRelyingPartyUUID(relyingPartyUUID);
client.setRelyingPartyName(relyingPartyName);
client.setHostUrl("http://some.host:8888"); //

NationalIdentity identity = new NationalIdentity("EE", "31111111111");

// The Relying party must create the new hash value for each new authentication request
AuthenticationHash authenticationHash = AuthenticationHash.generateRandomHash();

authenticationHash.calculateVerificationCode());

SmartIdAuthenticationResponse authenticationResponse = client
    .createAuthentication()
    .withNationalIdentity(identity) // to authenticate with document number: .withDocumentNumber("PNOEE-331111111111-XXXX-X")
    .withAuthenticationHash(authenticationHash)
    .withCertificateLevel("QUALIFIED") // certficate level can either be "QUALIFIED" or "ADVANCED"
    .authenticate();

AuthenticationResponseValidator authenticationResponseValidator = new AuthenticationResponseValidator();
SmartIdAuthenticationResult authenticationResult = authenticationResponseValidator.validate(authenticationResponse);
boolean isValid = authenticationResult.isValid();
```

Note that `verificationCode` should be displayed on the web page etc, so the person signing through the Smart-ID mobile app can verify if the verification code displayed on the phone matches with the one shown on the web page.

# Example of creating signature from existing hash

```java
SmartIdClient client = new SmartIdClient();
client.setRelyingPartyUUID(relyingPartyUUID);
client.setRelyingPartyName(relyingPartyName);
client.setHostUrl("http://some.host:8888");

SignableHash hashToSign = new SignableHash();
hashToSign.setHashType(HashType.SHA256);
hashToSign.setHashInBase64("0nbgC2fVdLVQFZJdBbmG7oPoElpCYsQMtrY0c0wKYRg=");

String verificationCode = hashToSign.calculateVerificationCode();

SmartIdSignature signature = client
    .createSignature()
    .withDocumentNumber(documentNumber)
    .withSignableHash(hashToSign)
    .withCertificateLevel("QUALIFIED")
    .sign();

byte[] signature = signature.getValue();
```

Note that `verificationCode` should be displayed on the web page etc.

# Example of creating signature from unhashed data

This is good case when we have some data that we want to sign, but it isn't transformed into a hash yet.
We can use `SignableData`, provide it with the wanted hash algorithm and the client will do the hashing for you.

```java
SmartIdClient client = new SmartIdClient();
client.setRelyingPartyUUID(relyingPartyUUID);
client.setRelyingPartyName(relyingPartyName);
client.setHostUrl("http://some.host:8888");

SignableData dataToSign = new SignableData("Some raw data to sign".getBytes());
dataToSign.setHashType(HashType.SHA256);

String verificationCode = dataToSign.calculateVerificationCode();

SmartIdSignature signature = client
    .createSignature()
    .withDocumentNumber(documentNumber)
    .withSignableData(dataToSign)
    .withCertificateLevel("QUALIFIED")
    .sign();

byte[] signature = signature.getValue();
```

# Example of creating signature from unhashed data

This is good case when we have some data that we want to sign, but it isn't transformed into a hash yet.
We can use `SignableData`, provide it with the wanted hash algorithm and the client will do the hashing for you.

```java
SmartIdClient client = new SmartIdClient();
client.setRelyingPartyUUID(relyingPartyUUID);
client.setRelyingPartyName(relyingPartyName);
client.setHostUrl("http://some.host:8888");

SignableData dataToSign = new SignableData("Some raw data to sign".getBytes());
dataToSign.setHashType(HashType.SHA256);

String verificationCode = dataToSign.calculateVerificationCode();

SmartIdSignature signature = client
    .createSignature()
    .withDocumentNumber(documentNumber)
    .withSignableData(dataToSign)
    .withCertificateLevel("QUALIFIED")
    .sign();

byte[] signature = signature.getValue();
```