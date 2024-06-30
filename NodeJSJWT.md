# NodeJS JWT Example

This repository demonstrates how to generate and verify JSON Web Tokens (JWT) in a NodeJS application using the `jsonwebtoken` library.

## Prerequisites

- NodeJS installed on your machine
- `jsonwebtoken` library installed

You can install `jsonwebtoken` using npm:

```sh
npm install jsonwebtoken
```

## Environment Variables

Ensure you have the following environment variables set up in your `.env` file:

```env
JWT_SECRET=your_jwt_secret_key
JWT_EXPIRATION=your_jwt_expiration_time
JWT_ISSUER=your_jwt_issuer
```

## JWT Functions

### Sign Access Token

The `signAccessToken` function generates a JWT for a given payload. It returns a promise that resolves with the token or rejects with an error.

```javascript
const JWT = require('jsonwebtoken');
const signAccessToken = (payload) => {
    try {
        return new Promise((resolve, reject) => {
            const options = {
                expiresIn: process.env.JWT_EXPIRATION,
                issuer: process.env.JWT_ISSUER,
                audience: payload._id.valueOf(),
            };
            JWT.sign(payload, process.env.JWT_SECRET, options, (error, token) => {
                if (error) {
                    reject(error);
                    return;
                }
                resolve(token);
            });
        });
    } catch (error) {
        return apiResponse(res, 500, error);
    }
};
```

### Verify Access Token

The `verifyAccessToken` function verifies a JWT from the request headers. If valid, it attaches the payload to `req.payload` and calls the next middleware. If invalid, it returns an appropriate response.

```javascript
const JWT = require('jsonwebtoken');
const verifyAccessToken = (req, res, next) => {
    try {
        if (!req.headers['authorization']) return apiResponse(res, 401, 'No Authorization Key Provided', []);
        const token = req.headers['authorization'];
        JWT.verify(token, process.env.JWT_SECRET, (err, payload) => {
            if (err) return apiResponse(res, 401, 'Invalid Authorization Token', []);
            req.payload = payload;
            next();
        });
    } catch (error) {
        return apiResponse(res, 500, error);
    }
};
```

## Usage Example

Here is an example of how to use the JWT functions in your application:

```javascript
// Assuming you have Express setup
const express = require('express');
const app = express();

app.post('/login', async (req, res) => {
    const payload = { _id: req.body._id }; // Example payload
    try {
        const token = await signAccessToken(payload);
        res.json({ token });
    } catch (error) {
        res.status(500).json({ error });
    }
});

app.get('/protected', verifyAccessToken, (req, res) => {
    res.json({ message: 'This is a protected route', payload: req.payload });
});

app.listen(3000, () => {
    console.log('Server running on port 3000');
});
```

## Notes

- Ensure the `JWT_SECRET` is kept secure and not hard-coded in a real application. Use environment variables for storing the secret key.
- Handle errors appropriately in a production environment, rather than just logging them or returning raw errors.

## License

This project is licensed under the MIT License.
