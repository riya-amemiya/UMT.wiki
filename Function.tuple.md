[umt](../wiki/globals) / tuple

# Function: tuple()

> **tuple**\<`Vs`\>(`validators`, `message?`): ((`values`) => [`ValidateCoreReturnType`](../wiki/Interface.ValidateCoreReturnType)\<`TupleInfer`\<`Vs`\>\>) & [`StandardSchemaV1`](../wiki/Interface.StandardSchemaV1)\<`TupleInfer`\<`Vs`\>, `TupleInfer`\<`Vs`\>\>

Defined in: [Validate/array/tuple.ts:36](https://github.com/riya-amemiya/UMT/blob/549887e7f86a3ca4e78f2f8332e9abcfa790f369/package/main/src/Validate/array/tuple.ts#L36)

Creates a tuple validator for fixed-length arrays whose elements are validated
position by position with their own validator

## Type Parameters

### Vs

`Vs` *extends* readonly `TupleElementValidator`[]

The tuple of validators, one per position (each return `type` field carries the element type)

## Parameters

### validators

`Vs`

Validators applied to the element at the same index

### message?

`string` = `""`

Custom error message when the value is not an array or its length differs from the number of validators

## Returns

((`values`) => [`ValidateCoreReturnType`](../wiki/Interface.ValidateCoreReturnType)\<`TupleInfer`\<`Vs`\>\>) & [`StandardSchemaV1`](../wiki/Interface.StandardSchemaV1)\<`TupleInfer`\<`Vs`\>, `TupleInfer`\<`Vs`\>\>

- Validator function for arrays of exactly `validators.length` elements that satisfy the validator at their index
