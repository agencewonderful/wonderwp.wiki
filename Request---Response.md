## Request ##

Should we introduce a Symfony like Request object?

Yes?
- Good practice
- Input security, no direct access to $_GET, post etc
- Could allow us to abstract parameters manipulation
- Could give us access to current page url as variable, to current page params as array
- Centralises and structures all these things under one object

Should we use the symfony one or create a smaller one?

No?
- Overkill

## Response ##

Should we introduce a Symfony like Response object?

Yes?
- Useful for APIs
- Controllers return always the same object

Yes as a reference you can use, but not mandatory for a controller to return it?

Should we use the symfony one or create a smaller one?

No?
- We don't reason in pages, but in page parts

