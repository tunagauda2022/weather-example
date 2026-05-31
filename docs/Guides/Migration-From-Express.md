<h1 align="center">Fastify</h1>

## Migrating from Express

This guide is intended to help developers migrating their applications from
[Express](https://expressjs.com/) to Fastify. It covers common patterns and
their Fastify equivalents, highlighting key differences and providing
side-by-side code examples.

### Table of Contents

- [Philosophy Differences](#philosophy-differences)
- [Application Setup](#application-setup)
- [Routing](#routing)
  - [Basic Routes](#basic-routes)
  - [Route Parameters](#route-parameters)
  - [Query Strings](#query-strings)
  - [Wildcard and Prefixed Routes](#wildcard-and-prefixed-routes)
- [Request and Reply](#request-and-reply)
  - [Request Object](#request-object)
  - [Reply Object](#reply-object)
- [Middleware](#middleware)
  - [Application-Level Middleware](#application-level-middleware)
  - [Using Express Middleware in Fastify](#using-express-middleware-in-fastify)
  - [Fastify Hooks as Middleware](#fastify-hooks-as-middleware)
- [Body Parsing](#body-parsing)
- [Error Handling](#error-handling)
- [Validation and Serialization](#validation-and-serialization)
- [Plugins and Encapsulation](#plugins-and-encapsulation)
  - [Router-Level Grouping](#router-level-grouping)
- [Decorators](#decorators)
- [Logging](#logging)
- [Serving Static Files](#serving-static-files)
- [Template Rendering](#template-rendering)
- [CORS](#cors)
- [Testing](#testing)
- [TypeScript](#typescript)
- [Summary of Key Differences](#summary-of-key-differences)

### Philosophy Differences
<a id="philosophy-differences"></a>

Express follows a middleware-centric model where everything, including routing,
is middleware. Fastify uses a **plugin-based architecture** with a well-defined
[request lifecycle](../Reference/Lifecycle.md). This provides better
encapsulation, built-in validation, automatic serialization, and improved
performance.

Key architectural differences include:

- **Middleware vs. Hooks**: Fastify replaces middleware with
  [hooks](../Reference/Hooks.md) that map to specific lifecycle events.
- **Plugins vs. `app.use()`**: Fastify uses
  [plugins](../Reference/Plugins.md) with `register()` for modular code
  organization and encapsulation.
- **Schema-based validation**: Fastify validates requests and serializes
  responses using [JSON Schema](../Reference/Validation-and-Serialization.md),
  providing both correctness and performance benefits.
- **Logging**: Fastify includes a built-in high-performance logger
  ([pino](https://github.com/pinojs/pino)) instead of relying on external
  libraries.

### Application Setup
<a id="application-setup"></a>

**Express:**
```js
const express = require('express')
const app = express()

app.get('/', (req, res) => {
  res.json({ hello: 'world' })
})

app.listen(3000, () => {
  console.log('Server listening on port 3000')
})
```

**Fastify:**
```js
const fastify = require('fastify')({ logger: true })

fastify.get('/', async (request, reply) => {
  return { hello: 'world' }
})

fastify.listen({ port: 3000 }, (err, address) => {
  if (err) {
    fastify.log.error(err)
    process.exit(1)
  }
})
```

Notable differences:
- Fastify accepts an options object at instantiation (e.g., `{ logger: true }`).
- Route handlers can be `async` functions that return the response body directly.
- The `listen` method accepts an options object with `port` and `host` properties.

### Routing
<a id="routing"></a>

#### Basic Routes
<a id="basic-routes"></a>

Fastify supports the same shorthand methods as Express (`get`, `post`, `put`,
`delete`, `patch`, `options`, `head`).

**Express:**
```js
app.get('/users', (req, res) => {
  res.json([{ name: 'Alice' }])
})

app.post('/users', (req, res) => {
  res.status(201).json({ name: req.body.name })
})
```

**Fastify:**
```js
fastify.get('/users', async (request, reply) => {
  return [{ name: 'Alice' }]
})

fastify.post('/users', async (request, reply) => {
  reply.code(201)
  return { name: request.body.name }
})
```

Fastify also supports a [full declaration](../Reference/Routes.md) syntax for
routes with schemas, hooks, and other options:

```js
fastify.route({
  method: 'POST',
  url: '/users',
  schema: {
    body: {
      type: 'object',
      required: ['name'],
      properties: {
        name: { type: 'string' }
      }
    },
    response: {
      201: {
        type: 'object',
        properties: {
          name: { type: 'string' }
        }
      }
    }
  },
  handler: async (request, reply) => {
    reply.code(201)
    return { name: request.body.name }
  }
})
```

#### Route Parameters
<a id="route-parameters"></a>

Route parameters work the same way in both frameworks, using the `:param`
syntax.

**Express:**
```js
app.get('/users/:id', (req, res) => {
  res.json({ userId: req.params.id })
})
```

**Fastify:**
```js
fastify.get('/users/:id', async (request, reply) => {
  return { userId: request.params.id }
})
```

#### Query Strings
<a id="query-strings"></a>

Both frameworks parse query strings automatically.

**Express:**
```js
app.get('/search', (req, res) => {
  res.json({ query: req.query.q })
})
```

**Fastify:**
```js
fastify.get('/search', async (request, reply) => {
  return { query: request.query.q }
})
```

Fastify can also validate query strings using JSON Schema:

```js
fastify.get('/search', {
  schema: {
    querystring: {
      type: 'object',
      required: ['q'],
      properties: {
        q: { type: 'string' },
        limit: { type: 'integer', default: 10 }
      }
    }
  }
}, async (request, reply) => {
  return { query: request.query.q, limit: request.query.limit }
})
```

#### Wildcard and Prefixed Routes
<a id="wildcard-and-prefixed-routes"></a>

**Express:**
```js
app.get('/docs/*', (req, res) => {
  res.send('Documentation')
})
```

**Fastify:**
```js
fastify.get('/docs/*', async (request, reply) => {
  return 'Documentation'
})
```

For route prefixing, see [Plugins and Encapsulation](#plugins-and-encapsulation).

### Request and Reply
<a id="request-and-reply"></a>

#### Request Object
<a id="request-object"></a>

Fastify wraps the Node.js `req` object in its own
[Request](../Reference/Request.md) object.

| Express          | Fastify             | Notes                                      |
|------------------|---------------------|--------------------------------------------|
| `req.params`     | `request.params`    | Same behavior                              |
| `req.query`      | `request.query`     | Same behavior                              |
| `req.body`       | `request.body`      | Same behavior; JSON parsed by default      |
| `req.headers`    | `request.headers`   | Same behavior                              |
| `req.ip`         | `request.ip`        | Same behavior                              |
| `req.hostname`   | `request.hostname`  | Same behavior                              |
| `req.method`     | `request.method`    | Same behavior                              |
| `req.url`        | `request.url`       | Same behavior                              |
| `req.originalUrl`| `request.url`       | Fastify does not modify `request.url`      |
| `req`            | `request.raw`       | Access the underlying Node.js `req` object |

#### Reply Object
<a id="reply-object"></a>

Fastify wraps the Node.js `res` object in its own
[Reply](../Reference/Reply.md) object.

| Express             | Fastify                | Notes                                     |
|---------------------|------------------------|-------------------------------------------|
| `res.status(code)`  | `reply.code(code)`     | Sets the HTTP status code                 |
| `res.json(obj)`     | `reply.send(obj)`      | Or `return obj` in async handlers         |
| `res.send(data)`    | `reply.send(data)`     | Same behavior                             |
| `res.set(k, v)`     | `reply.header(k, v)`   | Sets a response header                    |
| `res.type(type)`    | `reply.type(type)`     | Sets the Content-Type header              |
| `res.redirect(url)` | `reply.redirect(url)`  | Redirects the request                     |
| `res`               | `reply.raw`            | Access the underlying Node.js `res` object|

### Middleware
<a id="middleware"></a>

This is one of the most significant differences between Express and Fastify.

#### Application-Level Middleware
<a id="application-level-middleware"></a>

Express uses middleware functions chained with `app.use()`. In Fastify,
equivalent functionality is achieved using
[hooks](../Reference/Hooks.md).

**Express:**
```js
app.use((req, res, next) => {
  console.log(`${req.method} ${req.url}`)
  next()
})
```

**Fastify:**
```js
fastify.addHook('onRequest', async (request, reply) => {
  request.log.info(`${request.method} ${request.url}`)
})
```

Common hook equivalents:

| Express Pattern                 | Fastify Hook                                           |
|---------------------------------|--------------------------------------------------------|
| Logging / request tracking      | `onRequest`                                            |
| Authentication / authorization  | `preHandler` or `onRequest`                            |
| Body transformation             | `preParsing`                                           |
| Input validation (custom)       | `preValidation`                                        |
| Response transformation         | `onSend`                                               |
| Cleanup / metrics               | `onResponse`                                           |

For a complete overview, see the [Lifecycle](../Reference/Lifecycle.md) and
[Hooks](../Reference/Hooks.md) documentation.

#### Using Express Middleware in Fastify
<a id="using-express-middleware-in-fastify"></a>

To ease migration, Fastify supports Express-style middleware through the
[`@fastify/express`](https://github.com/fastify/fastify-express) or
[`@fastify/middie`](https://github.com/fastify/middie) plugins.

```js
await fastify.register(require('@fastify/express'))

// Now you can use Express middleware
fastify.use(require('cors')())
fastify.use(require('helmet')())
```

> ℹ️ Note:
> This approach is useful for incremental migration. For production
> applications, prefer native Fastify alternatives (e.g.,
> [`@fastify/cors`](https://github.com/fastify/fastify-cors),
> [`@fastify/helmet`](https://github.com/fastify/fastify-helmet)) for better
> performance.

#### Fastify Hooks as Middleware
<a id="fastify-hooks-as-middleware"></a>

An authentication middleware in Express compared with the equivalent Fastify
hook:

**Express:**
```js
function authMiddleware(req, res, next) {
  const token = req.headers.authorization
  if (!token) {
    return res.status(401).json({ error: 'Unauthorized' })
  }
  req.user = verifyToken(token)
  next()
}

app.use('/admin', authMiddleware)

app.get('/admin/dashboard', (req, res) => {
  res.json({ user: req.user })
})
```

**Fastify:**
```js
fastify.decorateRequest('user', null)

fastify.addHook('onRequest', async (request, reply) => {
  if (request.url.startsWith('/admin')) {
    const token = request.headers.authorization
    if (!token) {
      reply.code(401).send({ error: 'Unauthorized' })
      return
    }
    request.user = verifyToken(token)
  }
})

fastify.get('/admin/dashboard', async (request, reply) => {
  return { user: request.user }
})
```

A cleaner approach uses a plugin with encapsulated hooks:

```js
async function adminRoutes(fastify, options) {
  fastify.decorateRequest('user', null)

  fastify.addHook('onRequest', async (request, reply) => {
    const token = request.headers.authorization
    if (!token) {
      reply.code(401).send({ error: 'Unauthorized' })
      return
    }
    request.user = verifyToken(token)
  })

  fastify.get('/dashboard', async (request, reply) => {
    return { user: request.user }
  })
}

fastify.register(adminRoutes, { prefix: '/admin' })
```

### Body Parsing
<a id="body-parsing"></a>

Express requires explicit middleware to parse request bodies. Fastify parses
JSON and plain text bodies by default.

**Express:**
```js
app.use(express.json())
app.use(express.urlencoded({ extended: true }))

app.post('/data', (req, res) => {
  res.json(req.body)
})
```

**Fastify:**
```js
// JSON and text/plain parsing work out of the box
fastify.post('/data', async (request, reply) => {
  return request.body
})
```

To handle custom content types, use
[`addContentTypeParser`](../Reference/ContentTypeParser.md):

```js
fastify.addContentTypeParser(
  'application/x-www-form-urlencoded',
  { parseAs: 'string' },
  (req, body, done) => {
    const parsed = new URLSearchParams(body)
    done(null, Object.fromEntries(parsed))
  }
)
```

### Error Handling
<a id="error-handling"></a>

**Express:**
```js
// Route that throws
app.get('/error', (req, res, next) => {
  next(new Error('Something went wrong'))
})

// Error-handling middleware (four arguments)
app.use((err, req, res, next) => {
  console.error(err.stack)
  res.status(500).json({ error: err.message })
})
```

**Fastify:**
```js
// Route that throws
fastify.get('/error', async (request, reply) => {
  throw new Error('Something went wrong')
})

// Custom error handler
fastify.setErrorHandler((error, request, reply) => {
  request.log.error(error)
  reply.code(error.statusCode || 500).send({ error: error.message })
})
```

Key differences:
- Express uses a special four-argument middleware function for error handling.
- Fastify provides `setErrorHandler`, which receives the error, request, and
  reply objects. See [Errors](../Reference/Errors.md) for more details.
- In `async` handlers, thrown errors are caught automatically and forwarded to
  the error handler.
- Fastify supports a `statusCode` property on error objects to set the HTTP
  status code.

404 handling:

**Express:**
```js
app.use((req, res) => {
  res.status(404).json({ error: 'Not Found' })
})
```

**Fastify:**
```js
fastify.setNotFoundHandler((request, reply) => {
  reply.code(404).send({ error: 'Not Found' })
})
```

### Validation and Serialization
<a id="validation-and-serialization"></a>

Express does not include built-in validation. Libraries such as
[Joi](https://github.com/hapijs/joi) or
[express-validator](https://github.com/express-validator/express-validator) are
commonly used. Fastify has built-in schema-based validation and serialization
using [JSON Schema](../Reference/Validation-and-Serialization.md).

**Express (with manual validation):**
```js
app.post('/users', (req, res) => {
  const { name, email } = req.body
  if (!name || !email) {
    return res.status(400).json({ error: 'name and email are required' })
  }
  res.status(201).json({ name, email })
})
```

**Fastify (with JSON Schema):**
```js
fastify.post('/users', {
  schema: {
    body: {
      type: 'object',
      required: ['name', 'email'],
      properties: {
        name: { type: 'string' },
        email: { type: 'string', format: 'email' }
      }
    },
    response: {
      201: {
        type: 'object',
        properties: {
          name: { type: 'string' },
          email: { type: 'string' }
        }
      }
    }
  }
}, async (request, reply) => {
  reply.code(201)
  return { name: request.body.name, email: request.body.email }
})
```

Benefits of Fastify's approach:
- Validation errors are returned automatically with a `400` status code.
- Response serialization with `fast-json-stringify` provides a throughput
  increase of 10-20%.
- Schemas serve as self-documenting API contracts.

### Plugins and Encapsulation
<a id="plugins-and-encapsulation"></a>

Express uses `Router` to group routes. Fastify uses
[plugins](../Reference/Plugins.md) with `register()` for modular code
organization. Plugins create encapsulated scopes, meaning decorators and hooks
registered inside a plugin do not leak into sibling or parent contexts.

#### Router-Level Grouping
<a id="router-level-grouping"></a>

**Express:**
```js
// routes/users.js
const router = express.Router()

router.get('/', (req, res) => {
  res.json([{ name: 'Alice' }])
})

router.get('/:id', (req, res) => {
  res.json({ id: req.params.id })
})

module.exports = router

// app.js
app.use('/users', require('./routes/users'))
```

**Fastify:**
```js
// routes/users.js
async function userRoutes(fastify, options) {
  fastify.get('/', async (request, reply) => {
    return [{ name: 'Alice' }]
  })

  fastify.get('/:id', async (request, reply) => {
    return { id: request.params.id }
  })
}

module.exports = userRoutes

// app.js
fastify.register(require('./routes/users'), { prefix: '/users' })
```

Plugins can be nested and composed:

```js
async function apiRoutes(fastify, options) {
  fastify.register(require('./routes/users'), { prefix: '/users' })
  fastify.register(require('./routes/posts'), { prefix: '/posts' })
}

fastify.register(apiRoutes, { prefix: '/api/v1' })
```

To share decorators across sibling plugins, wrap the plugin with
[`fastify-plugin`](https://github.com/fastify/fastify-plugin):

```js
const fp = require('fastify-plugin')

async function dbPlugin(fastify, options) {
  const db = await connectToDatabase(options.uri)
  fastify.decorate('db', db)
}

module.exports = fp(dbPlugin)
```

### Decorators
<a id="decorators"></a>

Express allows attaching properties to `req` and `res` directly. Fastify uses
the [Decorators](../Reference/Decorators.md) API to extend the server, request,
and reply objects in a way that maintains optimal JavaScript engine performance.

**Express:**
```js
app.use((req, res, next) => {
  req.startTime = Date.now()
  next()
})
```

**Fastify:**
```js
fastify.decorateRequest('startTime', 0)

fastify.addHook('onRequest', async (request, reply) => {
  request.startTime = Date.now()
})
```

Using `decorateRequest` tells Fastify about the property shape upfront, enabling
JavaScript engine optimizations. See the
[Decorators](../Reference/Decorators.md) documentation for more details.

### Logging
<a id="logging"></a>

Express does not include a logger and typically relies on libraries like
[morgan](https://github.com/expressjs/morgan) or
[winston](https://github.com/winstonjs/winston). Fastify includes
[pino](https://github.com/pinojs/pino) as a built-in, high-performance logger.

**Express:**
```js
const morgan = require('morgan')
app.use(morgan('combined'))

app.get('/', (req, res) => {
  console.log('Handling request')
  res.json({ hello: 'world' })
})
```

**Fastify:**
```js
const fastify = require('fastify')({ logger: true })

fastify.get('/', async (request, reply) => {
  request.log.info('Handling request')
  return { hello: 'world' }
})
```

Each request is assigned a unique `reqId` for traceability. See the
[Logging](../Reference/Logging.md) documentation for configuration details.

### Serving Static Files
<a id="serving-static-files"></a>

**Express:**
```js
app.use('/public', express.static('public'))
```

**Fastify:**
```js
fastify.register(require('@fastify/static'), {
  root: require('node:path').join(__dirname, 'public'),
  prefix: '/public/'
})
```

### Template Rendering
<a id="template-rendering"></a>

**Express:**
```js
app.set('view engine', 'ejs')

app.get('/', (req, res) => {
  res.render('index', { title: 'Home' })
})
```

**Fastify:**
```js
fastify.register(require('@fastify/view'), {
  engine: { ejs: require('ejs') }
})

fastify.get('/', async (request, reply) => {
  return reply.view('index.ejs', { title: 'Home' })
})
```

### CORS
<a id="cors"></a>

**Express:**
```js
const cors = require('cors')
app.use(cors({ origin: 'https://example.com' }))
```

**Fastify:**
```js
fastify.register(require('@fastify/cors'), {
  origin: 'https://example.com'
})
```

### Testing
<a id="testing"></a>

Both frameworks support testing without starting a live server. Fastify provides
the built-in `inject` method to simulate HTTP requests.

**Express (with supertest):**
```js
const request = require('supertest')
const app = require('./app')

test('GET / returns hello', async () => {
  const response = await request(app).get('/')
  assert.strictEqual(response.status, 200)
  assert.deepStrictEqual(response.body, { hello: 'world' })
})
```

**Fastify (with inject):**
```js
const build = require('./app')

test('GET / returns hello', async () => {
  const app = build()
  const response = await app.inject({
    method: 'GET',
    url: '/'
  })
  assert.strictEqual(response.statusCode, 200)
  assert.deepStrictEqual(response.json(), { hello: 'world' })
})
```

No additional test libraries are required for HTTP injection. See the
[Testing](./Testing.md) guide for more details.

### TypeScript
<a id="typescript"></a>

Express requires separate `@types/express` type definitions. Fastify includes
TypeScript types out of the box.

**Express:**
```ts
import express, { Request, Response } from 'express'

const app = express()

app.get('/', (req: Request, res: Response) => {
  res.json({ hello: 'world' })
})
```

**Fastify:**
```ts
import Fastify, { FastifyRequest, FastifyReply } from 'fastify'

const fastify = Fastify({ logger: true })

fastify.get('/', async (request: FastifyRequest, reply: FastifyReply) => {
  return { hello: 'world' }
})
```

Fastify also supports [Type Providers](../Reference/Type-Providers.md) for
automatic type inference from JSON schemas.

### Summary of Key Differences
<a id="summary-of-key-differences"></a>

| Feature                | Express                              | Fastify                                     |
|------------------------|--------------------------------------|---------------------------------------------|
| Architecture           | Middleware-based                     | Plugin-based with encapsulation             |
| Routing                | `app.get()`, `express.Router()`      | `fastify.get()`, `fastify.register()`       |
| Middleware             | `app.use(fn)`                        | `fastify.addHook(event, fn)`                |
| Body parsing           | Requires `express.json()`            | Built-in JSON and text parsing              |
| Validation             | External libraries                   | Built-in JSON Schema validation             |
| Serialization          | Manual `JSON.stringify`              | Automatic via `fast-json-stringify`          |
| Error handling         | Error middleware `(err, req, res, next)` | `fastify.setErrorHandler(fn)`           |
| Logging                | External (morgan, winston)           | Built-in (pino)                             |
| TypeScript             | `@types/express` (DefinitelyTyped)   | Built-in type definitions                   |
| Testing                | Requires supertest or similar        | Built-in `inject` method                    |
| Performance            | Baseline                             | Significantly faster ([benchmarks](./Benchmarking.md)) |
