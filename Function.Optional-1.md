[umt](../wiki/globals) / Optional

# Function: Optional()

> **Optional**(`target`, `propertyKey`): `void`

Defined in: [Decorator/Optional.ts:19](https://github.com/riya-amemiya/UMT/blob/bbc06fb73080101b3035f21666a90fb1c67561a2/package/main/src/Decorator/Optional.ts#L19)

Property decorator that allows the decorated field to be `undefined`. When
the value is `undefined`, the other rules on the same field are skipped.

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
  @Optional
  @IsString
  nickname?: string;
}
```
