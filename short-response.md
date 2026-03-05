# Short Response Questions

Answer each question below in your own words. Aim for 3–5 sentences per answer. Be specific — use the exact terms and concepts from the lesson.

Your responses will each be evaluated out of 6 points. You can earn 3 points for writing quality and 3 points for the accuracy and precision of the technical content per question.

---

## Question 1: Express vs `node:http`

Express is described as a framework that "wraps" `node:http`. What does that mean? Compare how you would handle a `GET /api/users` request in `node:http` versus in Express. What does Express do for you automatically that you had to write manually with `node:http`?

**Your answer here**:

When we say that Express “wraps” node:http, it means that Express is built on top of Node’s built-in HTTP module and uses it internally, but provides higher-level abstractions to simplify server development. With node:http, you create a server using http.createServer((req, res) => {}) and manually check req.method and req.url to implement routing logic. For example, to handle a GET /api/users request, you would need to write conditional statements like if (req.method === 'GET' && req.url === '/api/users') and manually send a response using res.writeHead() and res.end().
In Express, you handle the same request by writing app.get('/api/users', handlerFunction), and Express automatically matches the HTTP method and path for you. Express also automatically parses route parameters, provides convenient methods like res.json() for sending JSON responses, and manages middleware execution flow with next(). Instead of manually building routing and response logic, Express abstracts those responsibilities into a clean and declarative API.

## Question 2: Endpoints, Controllers, and Middleware

What are **controllers** and **middleware** in Express? What are each responsible for and how do they work together to handle incoming requests?

**Your answer here**:

In Express, middleware are functions that run during the request–response cycle and have access to req, res, and next. Their job is to process the request before it reaches the final route handler. Middleware can log information, parse request bodies, serve static files, or modify the req object. They must either end the response or call next() to pass control to the next middleware or controller in the stack.
Controllers are the route handler functions that contain the main business logic for a specific endpoint. For example, a controller like listQuotes handles a GET /api/quotes request and sends back JSON using res.json(). Middleware runs first to prepare or validate the request, and once it calls next(), Express passes control to the matching controller. Together, middleware and controllers form a pipeline where middleware handles cross-cutting concerns and controllers generate the final response.

## Question 3: Query Strings and Route Parameters

How are **query strings** and **route parameters** similar? How are they different? In your answer, provide an example of when you would use each.

**Your answer here**:

Query strings and route parameters are both ways to send data from the client to the server as part of a URL, and Express makes both available on the req object. Query strings are accessed through req.query, while route parameters are accessed through req.params. In both cases, they allow the server to dynamically change its response based on values included in the request URL.
The difference is in how they are structured and what they are typically used for. A route parameter is part of the URL path itself, like /api/quotes/:id, and is usually used to identify a specific resource, such as GET /api/quotes/3 to fetch one quote by its id. A query string appears after a ? in the URL, like /api/quotes?topic=science, and is commonly used for filtering, sorting, or optional modifiers. In short, route parameters identify which resource you want, while query strings modify how you want the results returned.

## Question 4: Same-Origin Requests

For API fetch calls from a client-side application, explain the difference between fetching from endpoints with relative paths like `/api/quotes` and fetching from endpoints with a full URL like `https://dog.ceo/api/breeds/image/random`. Why do we not send a fetch using a url like `http://localhost:8080/api/quotes`?

**Your answer here**:

When a client-side application uses a relative path like /api/quotes, the browser automatically sends the request to the same origin (same protocol, domain, and port) that served the frontend. This works well when your Express server and frontend are running together on something like http://localhost:8080, because the browser already knows the base URL. The request is sent to the same server without hardcoding the domain.
A full URL like https://dog.ceo/api/breeds/image/random is used when you are requesting data from an external API hosted on a different domain. In that case, you must include the full protocol and domain so the browser knows where to send the request. These requests may also involve CORS rules because they are cross-origin.
We avoid using http://localhost:8080/api/quotes in our fetch calls because hardcoding the full URL makes the code less portable. If the app is deployed to production, the domain will no longer be localhost:8080, and every fetch call would need to be changed. Using a relative path keeps the code environment-agnostic and allows the browser to automatically resolve the correct origin.
