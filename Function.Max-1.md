[umt](../wiki/globals) / Max

# Function: Max()

> **Max**(`maximum`): (`target`, `propertyKey`) => `void`

Defined in: [Decorator/Max.ts:19](https://github.com/riya-amemiya/UMT/blob/b05a4a56f2f1fc1fff8b2bbdb1388e784fe011bd/package/main/src/Decorator/Max.ts#L19)

Property decorator factory that requires a numeric field to be less than or
equal to `maximum`. Non-numeric values fail. Reuses the existing
[maxValue](../wiki/Function.maxValue) validator.

## Parameters

### maximum

`number`

The largest accepted value.

## Returns

A property decorator.

(`target`, `propertyKey`) => `void`

## Example

```typescript
class Rating {
  @Max(5) stars = 0;
}
```
