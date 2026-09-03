[umt](../wiki/globals) / LengthBetween

# Function: LengthBetween()

> **LengthBetween**(`minimum`, `maximum`): (`target`, `propertyKey`) => `void`

Defined in: [Decorator/LengthBetween.ts:19](https://github.com/riya-amemiya/UMT/blob/de39a421c1f71feb187af685b9f2e12baa82d3ac/package/main/src/Decorator/LengthBetween.ts#L19)

Property decorator factory that requires a string or array field to have a
length within the inclusive range `[minimum, maximum]`. Values without a
numeric length fail.

## Parameters

### minimum

`number`

The smallest accepted length.

### maximum

`number`

The largest accepted length.

## Returns

A property decorator.

(`target`, `propertyKey`) => `void`

## Example

```typescript
class User {
  @LengthBetween(1, 20) name = "";
}
```
