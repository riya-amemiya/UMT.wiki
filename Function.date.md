[umt](../wiki/globals) / date

# Function: date()

> **date**(`message?`): ((`value`) => [`ValidateCoreReturnType`](../wiki/Interface.ValidateCoreReturnType)\<`Date`\>) & [`StandardSchemaV1`](../wiki/Interface.StandardSchemaV1)\<`Date`, `Date`\>

Defined in: [Validate/date/core.ts:20](https://github.com/riya-amemiya/UMT/blob/5afc6511c19902b6a956f2e3cc35b6ed39e5edd4/package/main/src/Validate/date/core.ts#L20)

Creates a Date validator. The validator checks both that the value is an
instance of Date and that it represents a valid moment in time (i.e. its
underlying timestamp is not NaN), so values created from invalid inputs
such as `new Date("not-a-date")` are rejected.

## Parameters

### message?

`string` = `""`

Custom error message for type validation

## Returns

((`value`) => [`ValidateCoreReturnType`](../wiki/Interface.ValidateCoreReturnType)\<`Date`\>) & [`StandardSchemaV1`](../wiki/Interface.StandardSchemaV1)\<`Date`, `Date`\>

- Validator function that checks if the value is a Date instance
