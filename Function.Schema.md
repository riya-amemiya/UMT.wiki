[umt](../wiki/globals) / Schema

# Function: Schema()

> **Schema**\<`Output`\>(`validator`): (`target`, `propertyKey`) => `void`

Defined in: [Decorator/Schema.ts:21](https://github.com/riya-amemiya/UMT/blob/91f9a550dc40cf5658548d118bce2a6c4e22857d/package/main/src/Decorator/Schema.ts#L21)

Property decorator factory that validates a field against any Standard
Schema V1 validator, including every UMT validator (`number()`,
`arrayOf()`, `object()`, ...). Only synchronous validators are supported;
a validator that returns a Promise is treated as a failure.

## Type Parameters

### Output

`Output`

The validated output type.

## Parameters

### validator

[`StandardSchemaV1`](../wiki/Interface.StandardSchemaV1)\<`unknown`, `Output`\>

A Standard Schema V1 compatible validator.

## Returns

A property decorator.

(`target`, `propertyKey`) => `void`

## Example

```typescript
class Box {
  @Schema(arrayOf(number())) values = [];
}
```
