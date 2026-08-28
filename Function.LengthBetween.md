[umt](../wiki/globals) / LengthBetween

# Function: LengthBetween()

> **LengthBetween**(`minimum`, `maximum`): (`target`, `propertyKey`) => `void`

Defined in: [Decorator/LengthBetween.ts:19](https://github.com/riya-amemiya/UMT/blob/22a444d3bceb3c17e83c12e1fd45ea63caaedd1e/package/main/src/Decorator/LengthBetween.ts#L19)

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
