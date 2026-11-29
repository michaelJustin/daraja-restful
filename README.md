# daraja-restful

> **This repository is no longer maintained.** The code has moved into the
> [Daraja HTTP Framework](https://github.com/michaelJustin/daraja-framework)
> itself. Please use it from there and report issues there.

## Where the code is now

The RESTful extension is now an optional unit set in daraja-framework
(added in [PR #572](https://github.com/michaelJustin/daraja-framework/pull/572)):

- [`source/optional/rs*.pas`](https://github.com/michaelJustin/daraja-framework/tree/master/source/optional)
  (`rsRestfulComponent`, `rsConfiguration`, `rsRoute`, `rsMediaTypes`)
- A JSON CRUD demo in
  [`demo/20_restful`](https://github.com/michaelJustin/daraja-framework/tree/master/demo/20_restful)

## API changes in the port

- **Path parameters** are passed to the handler as a separate `PathParams`
  argument instead of being merged into `Request.Params`. The handler
  signature is now
  `(Request: TdjRequest; Response: TdjResponse; PathParams: TStrings)`, and a
  query or form parameter with the same name no longer replaces a path
  parameter.
- **Route paths include the component's mapping.** Routes are matched against
  the path inside the context, so a component mapped to `/api/*` registers
  `&Path('/api/persons')`.

See the [demo README](https://github.com/michaelJustin/daraja-framework/blob/master/demo/20_restful/README.md)
for a full example.

## Legacy documentation

The rest of this page describes the old, unmaintained version of the code in
this repository.


### How does it work?

Here is a short example, it registers a request handler at path hello which handles HTTP GET requests, but only if the HTTP request also specifies that the client accepts responses with content type text/html. (A HTTP error response will be returned if the HTTP client tries to submit a POST request, or if the client specifies a different content type).

       &Path('hello');
       &Produces('text/html');
       GET
        (procedure(Request: TdjRequest; Response: TdjResponse)
         begin
           Response.ContentText := '<html>Hello world!</html>';
         end);

#### Path Parameters

The framework supports path parameters, so that http://mydomain.local/myapp/orders/123 will be routed to this parametrized request handler:

       &Path('orders/{orderId}')
       &Produces('text/html');       
       GET
        (procedure(Request: TdjRequest; Response: TdjResponse)
         begin
           Response.ContentText :=
             Format('<html>Thank you for your order %s</html>',
               [Request.Params.Values['orderId']]);
         end);         

#### Multiple Resource Representations

If a resource has more than one representation (HTML, XML or JSON), this can be handled using the same Path value but different MIME type Produces attributes:

       // respond to HTML browsers
       &Path('myresource');
       &Produces('text/html');
       GET(procedure(Request: TdjRequest; Response: TdjResponse)
           begin
             Response.ContentText :=
               '<html>Hello world!</html>';
           end);
        
       // respond to XML client
       &Path('myresource');
       &Produces('application/xml');
       GET(procedure(Request: TdjRequest; Response: TdjResponse)
           begin
             Response.ContentText := '<xml>Hello world!</xml>';
             Response.CharSet := 'utf-8';
       end);
        
       // respond to JSON client
       &Path('myresource');
       &Produces('application/json');
       GET(procedure(Request: TdjRequest; Response: TdjResponse)
           begin
             Response.ContentText := '{"msg":"Hello world!"}';
             Response.CharSet := 'utf-8';
       end);
