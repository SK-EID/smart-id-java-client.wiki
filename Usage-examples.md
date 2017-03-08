# How to use it
Here are examples of signature creation and authentication with Smart-ID Java client

# Signature creation example
This is a simple example of creating a signature from a existing hash

```java
SignableHash hashToSign = new SignableHash();
    hashToSign.setHashType(HashType.SHA256);
    hashToSign.setHashInBase64("0nbgC2fVdLVQFZJdBbmG7oPoElpCYsQMtrY0c0wKYRg=");
    String verificationCode = hashToSign.calculateVerificationCode(); // code to display on the web page etc.
    SmartIdSignature signature = client
        .createSignature()
        .withDocumentNumber("PNOEE-31111111111")
        .withSignableHash(hashToSign)
        .withCertificateLevel("ADVANCED")
        .sign();

    assertValidSignatureCreated(signature);
```