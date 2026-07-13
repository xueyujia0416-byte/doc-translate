# Getting Started with Express.js

Express is a fast, unopinionated, minimalist web framework for Node.js.

## Installation

```bash
npm install express
```

## Hello World

```javascript
const express = require('express');
const app = express();
const port = 3000;

app.get('/', (req, res) => {
  res.send('Hello World!');
});

app.listen(port, () => {
  console.log(`Server running at http://localhost:${port}`);
});
```

## Routing

Route definition takes the following structure:

```
app.METHOD(PATH, HANDLER)
```

### Parameters

| Parameter | Type     | Description                    |
|-----------|----------|--------------------------------|
| `app`     | `object` | The Express application instance |
| `METHOD`  | `string` | HTTP request method (get, post, etc.) |
| `PATH`    | `string` | Path on the server              |
| `HANDLER` | `function`| Callback executed when route matched |

## Notes

- Express is the most popular Node.js web framework
- Supports middleware for extending functionality
- Built on top of Node.js http module
