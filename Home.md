```
// Simple Example
HttpRequest.put("http://some.api.com/rest/endpoint")
  .setHeader("Content-Type", "application/json")
  .appendBody("{\"message\":\"Goodbye World!\"}")
  .send();
```
