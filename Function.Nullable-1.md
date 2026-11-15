[umt](../wiki/globals) / Nullable

# Function: Nullable()

> **Nullable**(`target`, `propertyKey`): `void`

Defined in: [Decorator/Nullable.ts:19](https://github.com/riya-amemiya/UMT/blob/976c1f6ca6c9a290714391d898e5e9de39f2781c/package/main/src/Decorator/Nullable.ts#L19)

Property decorator that allows the decorated field to be `null`. When the
value is `null`, the other rules on the same field are skipped.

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
class Profile {
  @Nullable
  @IsString
  bio: string | null = null;
}
```
