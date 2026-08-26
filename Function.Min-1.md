[umt](../wiki/globals) / Min

# Function: Min()

> **Min**(`minimum`): (`target`, `propertyKey`) => `void`

Defined in: [Decorator/Min.ts:19](https://github.com/riya-amemiya/UMT/blob/d04bbb1e9ed67780586a0cc9693c967c3747126d/package/main/src/Decorator/Min.ts#L19)

Property decorator factory that requires a numeric field to be greater than
or equal to `minimum`. Non-numeric values fail. Reuses the existing
[minValue](../wiki/Function.minValue) validator.

## Parameters

### minimum

`number`

The smallest accepted value.

## Returns

A property decorator.

(`target`, `propertyKey`) => `void`

## Example

```typescript
class Account {
  @Min(0) balance = 0;
}
```
