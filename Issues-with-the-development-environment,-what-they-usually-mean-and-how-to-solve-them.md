## TypeError: Cannot read properties of undefined (reading 'AUTH_URL')
<img width="824" alt="image" src="https://user-images.githubusercontent.com/1206987/166413383-33dd5e99-b2ff-4b4f-ae77-a66bea9f8bdd.png">

**Most likely caused by:** Your country config package is not running

## Unhandled Rejection (TypeError): Cannot read properties of undefined (reading 'svgCode')

<img width="1029" alt="image" src="https://user-images.githubusercontent.com/1206987/166412481-66d09b1d-4ab9-4da4-9e36-6534549de2c6.png">

**Most likely caused by:** `config` microservice isn't able to connect to MongoDB

If you're seeing 401 errors on the Network tab, log in again by navigating to http://localhost:3020.

<img width="742" alt="image" src="https://user-images.githubusercontent.com/1206987/166412580-a924885e-5f57-4711-a039-6a4ab0d3fe2f.png">

After logging in, check what's the response to the following request:

<img width="691" alt="image" src="https://user-images.githubusercontent.com/1206987/166412965-cad27f29-2d84-4008-8a9c-b235e68bd7db.png">

It shouldn't be an empty object

<img width="505" alt="image" src="https://user-images.githubusercontent.com/1206987/166412978-bde45600-e641-4bbc-91e0-9fadd37fed92.png">

If it is an empty object, open `packages/config/src/handlers/applicationConfigHandler.ts` and add a log statement to the following section of the code.

```ts
export default async function applicationHandler(
  request: Hapi.Request,
  h: Hapi.ResponseToolkit
) {
  try {
    // ...
  } catch (ex) {
    console.log(ex) // <- add this line
    logger.error(ex)
    return {}
  }
}
```

And try again. If it works straight away, the issue was most likely, that the `config` microservice could not connect to MongoDB (as it wasn't started on time). If it doesn't, then you should see an error.

