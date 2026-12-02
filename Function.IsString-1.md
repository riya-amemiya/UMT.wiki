[umt](../wiki/globals) / IsString

# Function: IsString()

> **IsString**(`target`, `propertyKey`): `void`

Defined in: [Decorator/IsString.ts:18](https://github.com/riya-amemiya/UMT/blob/5a13243fb1713e28b3a9965733eedb272e2d5a5e/package/main/src/Decorator/IsString.ts#L18)

Property decorator that requires the decorated field to hold a string.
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
class User {
  @IsString name = "";
}
```
