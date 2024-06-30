Sure, here's the improved `README.md` file for the Express rate limit example including the `apiResponse` function.

---

# Express Rate Limit Example

This repository demonstrates how to set up rate limiting in an Express application using the `express-rate-limit` library. Additionally, it includes a standardized API response function.

## Prerequisites

- NodeJS installed on your machine
- `express` and `express-rate-limit` libraries installed

You can install the required libraries using npm:

```sh
npm install express express-rate-limit
```

## Environment Variables

Ensure you have the following environment variables set up in your `.env` file:

```env
APP_DEBUG=true
RATE_LIMIT_TIME_MS=60000
RATE_LIMIT_COUNT=100
```

## Rate Limiting

### Set Rate Limit

The `setRateLimit` function configures the rate limiting for the Express application. It uses the `express-rate-limit` library to limit the number of requests from a single IP within a specified time window.

```javascript
const rateLimit = require('express-rate-limit');

const setRateLimit = rateLimit({
    windowMs: process.env.RATE_LIMIT_TIME_MS,
    limit: process.env.RATE_LIMIT_COUNT,
    standardHeaders: 'draft-7',
    legacyHeaders: false,
    message: async (req, res) => apiResponse(res, 429, 'API Rate Limit Exceeded'),
});
```

## API Response Function

The `apiResponse` function standardizes the API responses. It handles the response status, message, and data, and can show different messages based on the debug mode.

```javascript
const apiResponse = (res, status, message, data) => {
    let newMessage = '';
    let responseData = data || [];

    if (process.env.APP_DEBUG === 'true') {
        newMessage = message?.message || message;
    } else {
        newMessage = message.message ? 'Something went wrong, please try again later' : message;
    }

    res.status(status).send({ data: responseData, status: status, message: newMessage });
};
```

## Usage Example

Here is an example of how to use the rate limiting and API response function in your Express application:

```javascript
const express = require('express');
const app = express();
const { setRateLimit, apiResponse } = require('./utilities');

// Apply the rate limit to all requests
app.use(setRateLimit);

app.get('/', (req, res) => {
    res.send('Welcome to the Express Rate Limit Example!');
});

app.listen(3000, () => {
    console.log('Server running on port 3000');
});
```

## Notes

- Ensure environment variables like `JWT_SECRET` are kept secure and not hard-coded in a real application. Use environment variables for storing secret keys.
- Handle errors appropriately in a production environment, rather than just logging them or returning raw errors.
