[umt](../wiki/globals) / IsNumber

# Function: IsNumber()

> **IsNumber**(`target`, `propertyKey`): `void`

Defined in: [Decorator/IsNumber.ts:19](https://github.com/riya-amemiya/UMT/blob/22a444d3bceb3c17e83c12e1fd45ea63caaedd1e/package/main/src/Decorator/IsNumber.ts#L19)

Property decorator that requires the decorated field to hold a number.
String representations of numbers are rejected; only genuine numbers pass.
The rule is consumed by [validateInstance](../wiki/Function.validateInstance) and [Validatable](../wiki/Function.Validatable).

## Parameters

### target

`object`

The class prototype.

### propertyKey

`string` \| `symbol`

The decorated field.

## Returns

`void`

## Example

```typescript
class Product {
  @IsNumber price = 0;
}
```
