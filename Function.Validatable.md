[umt](../wiki/globals) / Validatable

# Function: Validatable()

> **Validatable**\<`T`\>(`base`): `T`

Defined in: [Decorator/Validatable.ts:28](https://github.com/riya-amemiya/UMT/blob/ea30b3bf6853969e1f5df4f712e264883098f611/package/main/src/Decorator/Validatable.ts#L28)

Class decorator that validates every decorated field when an instance is
constructed. Throws an Error joining all failure messages when validation
fails, so an invalid instance can never escape its constructor.

Validation runs after the wrapped constructor finishes, so it observes the
fully initialized instance regardless of the `useDefineForClassFields`
setting.

## Type Parameters

### T

`T` *extends* `AnyConstructor`

The decorated constructor type.

## Parameters

### base

`T`

The class being decorated.

## Returns

`T`

A subclass that validates on construction.

## Example

```typescript
@Validatable
class Product {
  @IsNumber price = 0;
}
new Product(); // throws when price is not a number
```
