[umt](../wiki/globals) / bitwise

# Function: bitwise()

> **bitwise**(`x`, `k`, `direction?`): `number`

Defined in: [Math/bitwise.ts:13](https://github.com/riya-amemiya/UMT/blob/4a98ccdef4484c71c0a6b49789e55da42f6146e5/package/main/src/Math/bitwise.ts#L13)

Performs bit rotation on a number

## Parameters

### x

`number`

32-bit integer to rotate

### k

`number`

Number of bits to rotate

### direction?

`"left"` \| `"right"` = `"left"`

Direction of rotation ('left' or 'right')

## Returns

`number`

The result after rotating k bits in the specified direction

## Example

```ts
const resultLeft = bitwise(0x12345678, 8);
console.log(resultLeft.toString(16)); // '34567812'
const resultRight = bitwise(0x12345678, 8, 'right');
console.log(resultRight.toString(16)); // '78123456'
```
