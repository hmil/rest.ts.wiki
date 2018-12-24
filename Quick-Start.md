This guide shows how to use Rest.ts to create and consume a type-safe HTTP API between a Node.js app and a browser or another Node.js app.

We will first create the abstract definition of the API, then create an express.js implementation of this API, and finally we will consume this API from a JavaScript client.

## 0. Project structure

This part provides a context for the code samples given in the next sections. You may skip it if you already have a project, and you already have a rough idea of how you want to integrate Rest.ts in your project.

Let's create a project like so:

```
/
+- tsconfig.json
+- package.json
+- src
  +- shared
  | +- api.ts
  | +- dto.ts
  +- server
  | +- main-server.ts
  +- client
    +- main-client.ts
```

For the purpose of this example, we will consider a single TypeScript project containing two node.js applications: a client and a server. We split the code in three root directories: one for the client, one for the server, and one for the shared definitions.

> ℹ️In practice, your project will likely be different: you may have a browser app, you may have split the code across different npm packages, etc.
> This example provides a very simple project structure so we can focus the discussion on Rest.ts usage, rather than get lost in the rabbit hole of Node.js project architecture.

Let's add the minimum required boilerplate for our project:

package.json:
```json
{
  "name": "rest.ts-test",
  "private": true,
  "version": "0.0.0",
  "description": "Getting started with rest.ts"
}
```

tsconfig.json:
```json
{
    "compilerOptions": {
        "strict": true
    },
    "include": [
        "src/**/*.ts"
    ]
}
```


## 2. Define your API

The `rest-ts-core` package provides a set of utilities to create API definitions.

Start by installing this package

```
npm install --save rest-ts-core
```

Now, the first thing you want to do is to define some **data models** for your API. They define the types of the data that you will send over the wire.

src/shared/dto.ts:
```ts

/**
 * This class represents the main model we will work with: a scientific publication.
 */
export class Publication {
    constructor(
        public readonly authors: string[],
        public readonly title: string,
        public readonly body: string,
        public readonly isPublished: boolean
    ) {
    }
}

/**
 * This model represents a list of publications for a given category.
 */
export class PublicationsList {
    constructor(
        public readonly publications: Publication[],
        public readonly category: string
    ) {
    }
}

/**
 * This is returned by the server when a publication has been successfully published.
 * We don't need to return the full model so instead we only return the database `id` of the publication.
 */
export class CreatePublicationResponse {
    constructor(
        public readonly id: string
    ) {}
}

/**
 * As an alternative to classes, you may also use a variable. Note that the member values don't matter.
 * What matters is the **type** of the members
 */
export const RemovePublicationResponse = {
    // See how we use 'as' to make the type more precise. 
    success: 'ok' as 'ok' | 'failure',
    error: null as null | string,

    // Here, we don't use 'as' because the type 'string' is what we want.
    // The actual text in the string doesn't matter.
    userMessage: 'some string'
}

```

The second step consists in creating the actual API definition. An API definition consists in a series of endpoints, each allowing you to perform some action on the data model.

src/shared/api.ts:
```ts
import { GET, POST, DELETE, defineAPI } from 'rest-ts-core';
import { PublicationsList, Publication, CreatePublicationResponse, RemovePublicationResponse } from './dto';

/**
 * This is our REST API definition.
 */
export const myPublicationAPI = defineAPI({   
    
    /**
     * We have a GET endpoint at "/publications/:category", which we name "listPublications".
     * 
     * It takes a "category" path parameter and returns a `PublicationList`.
     */
    listPublications: GET `/publications/${'category'}`
        .response(PublicationsList),

    /**
     * Next is a POST endpoint at "/publications", named "addPublication".
     * 
     * It takes a `Publication` body parameter, attempts to add this publication
     * to the database, and returns `CreatePublicationResponse` if all went well.
     */
    addPublication: POST `/publications`
        .body(Publication)
        .response(CreatePublicationResponse),

    /**
     * Finally, we define a way to remove a publication with the DELETE HTTP method.
     */
    removePublication: DELETE `/publications/${'id'}`
        .response(RemovePublicationResponse)
});
```

You will never use `myPublicationAPI` directly. This is an opaque object which encodes your API definition in the type system as well as the runtime. In order to use this object, you need a module that is able to decode it.

> ℹ️ You can consider this object as a recipe that explains how your API works. In the next section, we will see how to pass this recipe to other modules so we can start doing useful stuff.

The following piece of code might appear strange if you are not familiar with advanced ECMAScript features:

```ts
GET `/publications/${'category'}`
    .response(PublicationsList),
```

What we are using here is called a [tagged template literal](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Template_literals#Tagged_templates). Using the dollar-bracket (`${}`) notation, we can define dynamic path parameters for our route. The static and dynamic chunks are passed to the `GET` function, which analyzes the type and encode the type information for this endpoint. Then, we invoke the `.response()` method on the object returned by the tagged literal.

## 3. Implement this API

Now that we've described how our API works, let's write an express router that implements this contract.

We will use `rest-ts-express` for that. We will also need `express` to create the HTTP server stack, and `body-parser` to parse the incoming data.

```
npm install --save rest-ts-express express body-parser @types/express
```

---

⚠️ **WORK IN PROGRESS**  The remainder of this guide is under construction. The instructions below correspond to the previous iteration of this guide and are inconsistent with the instructions above. ⚠️ 

---

```ts
import { createRouter } from 'rest-ts-express';
import { FlowerAPI } from './flowerAPI';

const myApiRouter = buildRouter(FlowerAPI, (_) => _
    .listFlowers(async (req, res) => {
        // Write your handler code here and return the response like so:
        return myFlowersObject;
    })
    
    .addFlower(async (req, res) => {
    
    })
    
    .getFlowerDetails(async (req, res) => {
    
    })
);

// ... then, in your express application:

app.use('/api', myApiRouter);

```

## 3. Consume the API

The package `rest-ts-axios` lets you bind an API definition to an instance of axios<sup>*</sup>.

```ts
import { createConsumer } from 'rest-ts-axios';
import { FlowerAPI } from './flowerAPI';

const driver = axios.instance({
    baseURL: 'http://localhost:3000/api',
    // You can add global settings here such as authentication headers
});

// Create the binding once...
const api = createConsumer(FlowerAPI, driver);

// ...then use it anywhere in your client code
const roseResponse = await api.addFlower({
    body: new Flower('red', 'rose')
});

// The response is fully type-checked out of the box!
roseResponse.data.id; // type: string
```

<sub><sup>*</sup>[axios](https://github.com/axios/axios) is the best cross-platform HTTP client for TypeScript out there.</sub>

---


## What next?

Once you get familiar with the basics of Rest.ts, you might want to read the guide [usage with Runtypes](TODO). [Runtypes](https://github.com/pelotom/runtypes) is a library that helps you write type-safe [Data Transfer Objects](https://en.wikipedia.org/wiki/Data_transfer_object) (DTOs, objects that get serialized and passed between systems). Rest.ts has first class support for Runtypes and I highly recommend using these libraries together.

If you are looking for a specific feature, take a look at the [API documentation](https://code.hmil.fr/rest.ts/index.html) to see if it is already included. If not, feel free to file an issue on GitHub.