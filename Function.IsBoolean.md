[umt](../wiki/globals) / IsBoolean

# Function: IsBoolean()

> **IsBoolean**(`target`, `propertyKey`): `void`

Defined in: [Decorator/IsBoolean.ts:17](https://github.com/riya-amemiya/UMT/blob/b05a4a56f2f1fc1fff8b2bbdb1388e784fe011bd/package/main/src/Decorator/IsBoolean.ts#L17)

Property decorator that requires the decorated field to hold a boolean.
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
class Settings {
  @IsBoolean enabled = false;
}
```
