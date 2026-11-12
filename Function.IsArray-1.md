[umt](../wiki/globals) / IsArray

# Function: IsArray()

> **IsArray**(`target`, `propertyKey`): `void`

Defined in: [Decorator/IsArray.ts:18](https://github.com/riya-amemiya/UMT/blob/3b3c0e908da2c121cf2d3c2ee52f05133085b1c8/package/main/src/Decorator/IsArray.ts#L18)

Property decorator that requires the decorated field to hold an array.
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
class Cart {
  @IsArray items = [];
}
```
