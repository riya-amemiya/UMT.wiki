[umt](../wiki/globals) / defaultTo

# Function: defaultTo()

> **defaultTo**\<`D`\>(`defaultValue`): \<`T`\>(`value`) => `D` \| `NonNullable`\<`T`\>

Defined in: [Pipe/defaultTo.ts:10](https://github.com/riya-amemiya/UMT/blob/0eac3d1b40a96b7894a5cf294645cfc734c8a2e8/package/main/src/Pipe/defaultTo.ts#L10)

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
