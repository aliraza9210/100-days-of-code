# Day 02: Express Middleware

Middleware is a function that runs between the request and the response in Express. It can check, change, or stop the request before it reaches the route.

Example: in LunchApp, before showing orders, a middleware checks if the user is logged in. If not, it sends back 401 Unauthorized instead of the order data.

```js
function checkLogin(req, res, next) {
  if (!req.user) return res.status(401).json({ message: "Please login first" });
  next();
}
```

Tomorrow: test case components.
