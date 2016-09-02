```java
// Simple Put
HttpRequest.put("http://some.api.com/rest/endpoint")
  .setHeader("Content-Type", "application/json")
  .appendToBody("{\"message\":\"Goodbye World!\"}")
  .send();
```
```java
// More Verbose Post
HttpResponse response = new HttpRequest(HttpRequest.Method.POST, "http://some.api.com/form/handler.php")
  .setHeader("Content-Type", "application/x-www-form-urlencoded")
  .appendToBody("username=derptastic&password=whyareyoudoingthis")
  .send();
```
```java
// Why so verbose
final HttpRequest request;
final HttpResponse response;
final JsonThing json;

request = new HttpRequest(HttRequest.Method.PUT, "http://a.place.com/on/the/internet");

request.setHeader("Content-Type", "application/json");
request.setBody(json);

// Java 8 Error Handling
request.addErrorHandler((request, error) -> System.out.println("Something happened"));

// < Java 8 Error Handling
request.addErrorHandler(new HttpErrorHandler() {
  @Override
  public void handle( final HttpRequest request, final IOException exception )
  {
    System.out.println("There was an error.");
  }
});

request.followRedirects();

response = request.send();
```
