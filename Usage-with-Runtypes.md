
**Rest.ts works best with [runtypes](https://github.com/pelotom/runtypes)**.  
If you define your DTOs with runtypes, then `rest-ts-express` automatically takes care of validating the incoming data against the expected type. This helps you prevent bugs and vulnerabilities by [not trusting user input](https://www.owasp.org/index.php/Don%27t_trust_user_input) and [enforcing type checking at the boundary](https://lorefnon.tech/2018/03/25/typescript-and-validations-at-runtime-boundaries/).

```ts
import * as rt from 'runtypes';
import { defineAPI, GET, POST } from 'rest-ts-core';

const Flower = rt.Record({
   name: rt.String,
   color: rt.String,
   id: rt.String
});

// Note how runtypes makes it less awkward to define union types
const FlowerIndexedAttribute = rt.Union('color', 'name');

export const flowerAPI = defineAPI({
    listFlowers: GET `/flowers`
        .query({
            'sortBy': FlowerIndexedAttribute,
            'filterBy': FlowerIndexedAttribute
        })
        .response(rt.Array(Flower))

    addFlower: POST `/flowers`
        // POST body data will be validated by the server. If it doesn't
        // conform to the expected type, a 400 error is returned.
        .body(Flower)
        .response(rt.Record({
            id: rt.String
        }))
});
```