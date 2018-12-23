This guide shows how to use Rest.ts to create and consume a type-safe HTTP API between a Node.js app and a browser or another Node.js app.

We will first create the abstract definition of the API, then create an express.js implementation of this API, and finally we will consume this API from a JavaScript client.

## 1. Define your API

The `rest-ts-core` package provides a set of utilities to create API definitions.

```ts
import { defineAPI, GET, POST } from 'rest-ts-core';

class Flower {
    id: string;
    color: string;
    name: string;
}

class FlowerDetail extends Flower {
    discoverer: string;
    description: string;
    extinct: boolean;
}

const FlowerIndexedAttribute = 'name' as 'name' | 'color';

export const FlowerAPI = defineAPI({
  
    listFlowers: GET `/flowers`
        .query({
            'sortBy': FlowerIndexedAttribute,
            'filterBy': FlowerIndexedAttribute
        })
        .response(Flower[]),
        
    addFlower: POST `/flowers`
        .body(Flower)
        .response({ id: 'string' }),
        
    getFlowerDetails: GET `/flowers/${'id'}/details`
        .response(FlowerDetail)
});
```

## 2. Create a server for this API

Use `rest-ts-express` to create a binding for an expressjs server.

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