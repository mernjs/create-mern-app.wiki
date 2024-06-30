# NodeJS Encryption & Decryption

This repository demonstrates how to use `CryptoJS` for encrypting and decrypting data in a NodeJS application.

## Prerequisites

- NodeJS installed on your machine
- `crypto-js` library installed

You can install `crypto-js` using npm:

```sh
npm install crypto-js
```

## Encryption and Decryption Functions

### Encryption

The `encrypt` function takes a data object as input, converts it to a JSON string, and encrypts it using the AES encryption algorithm with a secret key.

```javascript
const CryptoJS = require('crypto-js');
const ENCRYPTION_SECRET_KEY = "KALSJDFKAJS3LJLJ45LKJ2L346KLJLK23";

const encrypt = (data) => {
    try {
        if (!data) return;
        return CryptoJS.AES.encrypt(JSON.stringify(data), ENCRYPTION_SECRET_KEY).toString();
    } catch (error) {
        console.log(error);
    }
};
```

### Decryption

The `decrypt` function takes the encrypted data as input, decrypts it using the AES decryption algorithm with the same secret key, and parses the resulting JSON string back into a JavaScript object.

```javascript
const decrypt = (data) => {
    try {
        if (!data) return;
        const bytes = CryptoJS.AES.decrypt(data, ENCRYPTION_SECRET_KEY);
        return JSON.parse(bytes.toString(CryptoJS.enc.Utf8));
    } catch (error) {
        console.log(error);
    }
};
```

## Usage Example

Here is an example of how to use the encryption and decryption functions:

```javascript
const data = {
    name: "ABC",
    password: "Qwerty@123"
};

const encryptedData = encrypt(data);
console.log("ENCRYPTED DATA ==>>", encryptedData);

const decryptedData = decrypt(encryptedData);
console.log("DECRYPTED DATA ==>>", decryptedData);
```

## Output

When you run the above example, you should see output similar to the following:

```
ENCRYPTED DATA ==>> U2FsdGVkX1+...
DECRYPTED DATA ==>> { name: 'ABC', password: 'Qwerty@123' }
```

## Notes

- Ensure that the `ENCRYPTION_SECRET_KEY` is kept secure and not hard-coded in a real application. Consider using environment variables for storing the secret key.
- Handle the errors appropriately in a production environment, instead of just logging them.
