# openapi-arktype

Generate [ArkType](https://arktype.io) validators from OpenAPI 3.x specifications. Works as a runtime library or a static code generator.

## Install

```sh
bun add openapi-arktype
```

## Runtime usage

Load an OpenAPI spec from a file, URL, or inline object and get back typed validators.

```typescript
import { createClient } from "openapi-arktype"

const client = await createClient({ path: "./petstore.yaml" })
// or: createClient({ url: "https://petstore.example.com/openapi.json" })
// or: createClient({ spec: { openapi: "3.1.0", ... } })

// Validate data against component schemas
const result = client.schemas.Pet({ id: 1, name: "Fido" })

// Get validators for a specific operation
const op = client.operation("get", "/pets")
op.queryParams({ limit: 10 })
op.responses["200"]["application/json"]([{ id: 1, name: "Fido" }])

// Navigate the API description
client.api.paths["/pets"].operations.get.operationId // "listPets"
client.api.schemas.Pet.metadata.description

// Check for unsupported features that were stripped
client.diagnostics.forEach(d => console.warn(d.message))
```

## Code generation

Generate clean, readable TypeScript files with ArkType validators.

### CLI

```sh
bunx openapi-arktype generate -i petstore.yaml -o ./src/api/
```

### Programmatic

```typescript
import { generate } from "openapi-arktype"

const result = await generate({
  path: "./petstore.yaml",
  outDir: "./src/api/",
})
```

### Generated output

**schemas.ts**

```typescript
import { type } from "arktype"

export const Pet = type({
  "id": "number.integer",
  "name": "string>=1",
  "tag?": "string",
  "email?": "string.email",
})

export const Status = type.enumerated("available", "pending", "sold")
```

**operations.ts**

```typescript
import { type } from "arktype"
import { Pet, Error } from "./schemas.js"

export const listPets = {
  queryParams: type({
    "limit?": "number.integer>=1<=100",
  }),
  responses: {
    "200": {
      "application/json": Pet.array(),
    },
    "default": {
      "application/json": Error,
    },
  },
}
```

## OpenAPI version support

Both OpenAPI 3.0 and 3.1 are supported. 3.0 specs are automatically upgraded to 3.1 (handling `nullable`, `exclusiveMinimum`/`exclusiveMaximum` boolean-to-number conversion, etc.).

## Format mapping

OpenAPI `format` keywords are mapped to ArkType builtins where possible:

| OpenAPI format | ArkType keyword |
|---|---|
| `date-time` | `string.date.iso` |
| `email` | `string.email` |
| `uri` / `url` | `string.url` |
| `uuid` | `string.uuid` |
| `ipv4` | `string.ip.v4` |
| `ipv6` | `string.ip.v6` |

Unknown formats are stripped with a diagnostic warning.

## Limitations

- `$ref` resolution is handled by `@scalar/openapi-parser`'s `dereference()` — external file references require the spec to be loaded from disk or URL
- `discriminator` is stripped (the accompanying `oneOf`/`anyOf` keywords handle correctness)
- `not` keyword falls back to `type.unknown`
- `additionalProperties` as a schema object (map types) is not yet supported — only `true`/`false`
- `if`/`then`/`else` conditional schemas are not supported
- `oneOf` is treated as `anyOf` (union, not exclusive)

## License

MIT
