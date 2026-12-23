[umt](../wiki/globals) / defaultTo

# Function: defaultTo()

> **defaultTo**\<`D`\>(`defaultValue`): \<`T`\>(`value`) => `D` \| `NonNullable`\<`T`\>

Defined in: [Pipe/defaultTo.ts:10](https://github.com/riya-amemiya/UMT/blob/5c3c1c72f017b68d1682f61639cafd77d8f75e2e/package/main/src/Pipe/defaultTo.ts#L10)

Creates a pipe operator that replaces null or undefined with a default value

## Type Parameters

### D

`D`

## Parameters

### defaultValue

`D`

The value returned when the input is null or undefined

## Returns

An operator that returns the input or the default value

\<`T`\>(`value`) => `D` \| `NonNullable`\<`T`\>

## Example

```ts
pipe(undefined, defaultTo("")); // ""
pipe("text", defaultTo("")); // "text"
```
