[umt](../wiki/globals) / IsBoolean

# Function: IsBoolean()

> **IsBoolean**(`target`, `propertyKey`): `void`

Defined in: [Decorator/IsBoolean.ts:17](https://github.com/riya-amemiya/UMT/blob/ee970310342edbd08457dafffe4517efe004d3c2/package/main/src/Decorator/IsBoolean.ts#L17)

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
