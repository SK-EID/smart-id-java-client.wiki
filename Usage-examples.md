# How to use it
Here are examples of signature creation and authentication with Smart-ID Java client

# Signature creation of existing hash example

```java
SignableHash hashToSign = new SignableHash();
hashToSign.setHashType(HashType.SHA256);
hashToSign.setHashInBase64("0nbgC2fVdLVQFZJdBbmG7oPoElpCYsQMtrY0c0wKYRg=");

String verificationCode = hashToSign.calculateVerificationCode();

SmartIdSignature signature = client
    .createSignature()
    .withRelyingPartyUUID(relyingPartyUuid)
    .withRelyingPartyName(relyingPartyName)
    .withDocumentNumber(documentNumber)
    .withSignableHash(hashToSign)
    .withCertificateLevel("QUALIFIED")
    .sign();

byte[] signature = signature.getValue();
```

Note that `verificationCode` should be displayed on the web page etc, so when the person is signing on the mobile phone can verify if the verification code displayed on the phone matches with the one shown on the web page.

# Example of signature creation of unhashed data

This is good case when we have some data that we want to sign, but it isn't in hashed form yet.
We can use `SignableData`, provide it with the wanted hash algorithm and the client will deal with thehashing itself.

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
    .withRelyingPartyUUID(relyingPartyUuid)
    .withRelyingPartyName(relyingPartyName)
    .withDocumentNumber(documentNumber)
    .withSignableData(dataToSign)
    .withCertificateLevel("QUALIFIED")
    .sign();

byte[] signature = signature.getValue();
```