# How to use it
Here are examples of signature creation and authentication with Smart-ID Java client

# Basic signature creation example
This is a simple example of creating a signature from a existing hash

```java
SignableHash hashToSign = new SignableHash();
hashToSign.setHashType(HashType.SHA256);
hashToSign.setHashInBase64("0nbgC2fVdLVQFZJdBbmG7oPoElpCYsQMtrY0c0wKYRg=");

String verificationCode = hashToSign.calculateVerificationCode(); // to display on a web page etc.

SmartIdSignature signature = client
    .createSignature()
    .withDocumentNumber(documentNumber)
    .withSignableHash(hashToSign)
    .withCertificateLevel("QUALIFIED")
    .sign();

byte[] signature = signature.getValue();
```