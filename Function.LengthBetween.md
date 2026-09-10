[umt](../wiki/globals) / LengthBetween

# Function: LengthBetween()

> **LengthBetween**(`minimum`, `maximum`): (`target`, `propertyKey`) => `void`

Defined in: [Decorator/LengthBetween.ts:19](https://github.com/riya-amemiya/UMT/blob/877af40522930b2d3e74699a575a3dc4b2113bd7/package/main/src/Decorator/LengthBetween.ts#L19)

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
