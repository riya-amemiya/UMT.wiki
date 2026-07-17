[umt](../wiki/globals) / dedent

# Function: dedent()

> **dedent**(`string_`, ...`values`): `string`

Defined in: [String/dedent.ts:19](https://github.com/riya-amemiya/UMT/blob/d192f5e778066dfa5aab63eccc32f57b03c4d6c8/package/main/src/String/dedent.ts#L19)

Removes the minimum common leading whitespace from each line of the input.
Works as a plain function or as a tagged template literal.

## Parameters

### string\_

`string` \| `TemplateStringsArray`

Input string or template strings array

### values

...`unknown`[]

Interpolated values when used as a tag

## Returns

`string`

Dedented string

## Examples

```ts
dedent(`
  line1
    line2
`); // "\nline1\n  line2\n"
```

```ts
dedent`
  value: ${1}
`; // "\nvalue: 1\n"
```
