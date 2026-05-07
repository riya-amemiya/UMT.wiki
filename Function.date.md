[umt](../wiki/globals) / date

# Function: date()

> **date**(`message?`): (`value`) => [`ValidateCoreReturnType`](../wiki/Interface.ValidateCoreReturnType)\<`Date`\>

Defined in: [Validate/date/core.ts:16](https://github.com/riya-amemiya/UMT/blob/26b1a5c57be366d5f821c21834a2167264c80b42/package/main/src/Validate/date/core.ts#L16)

Creates a Date validator. The validator checks both that the value is an
instance of Date and that it represents a valid moment in time (i.e. its
underlying timestamp is not NaN), so values created from invalid inputs
such as `new Date("not-a-date")` are rejected.

## Parameters

### message?

`string`

Custom error message for type validation

## Returns

- Validator function that checks if the value is a Date instance

(`value`) => [`ValidateCoreReturnType`](../wiki/Interface.ValidateCoreReturnType)\<`Date`\>
