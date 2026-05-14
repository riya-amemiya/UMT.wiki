[umt](../wiki/globals) / map

# Function: map()

> **map**\<`KV`, `VV`, `K`, `V`\>(`keyValidator?`, `valueValidator?`, `message?`): (`value`) => [`ValidateCoreReturnType`](../wiki/Interface.ValidateCoreReturnType)\<`Map`\<`K`, `V`\>\>

Defined in: [Validate/map/core.ts:28](https://github.com/riya-amemiya/UMT/blob/ee0086178393bc18d7a6a3fb90943499bff291a5/package/main/src/Validate/map/core.ts#L28)

Creates a Map validator. The validator can optionally accept per-entry key
and value validators that are applied to every entry of the map. When the
value-side validator is provided, the entry validators short-circuit on the
first failure and surface the failing message, mirroring `arrayOf()`.

## Type Parameters

### KV

`KV` *extends* (`value`) => [`ValidateCoreReturnType`](../wiki/Interface.ValidateCoreReturnType)\<`unknown`\> = (`value`) => [`ValidateCoreReturnType`](../wiki/Interface.ValidateCoreReturnType)\<`unknown`\>

Validator for the map key

### VV

`VV` *extends* (`value`) => [`ValidateCoreReturnType`](../wiki/Interface.ValidateCoreReturnType)\<`unknown`\> = (`value`) => [`ValidateCoreReturnType`](../wiki/Interface.ValidateCoreReturnType)\<`unknown`\>

Validator for the map value

### K

`K` = [`MapExtractValidatedType`](../wiki/TypeAlias.MapExtractValidatedType)\<`KV`\>

### V

`V` = [`MapExtractValidatedType`](../wiki/TypeAlias.MapExtractValidatedType)\<`VV`\>

## Parameters

### keyValidator?

`KV`

Validator applied to every key

### valueValidator?

`VV`

Validator applied to every value

### message?

`string`

Custom error message for type validation

## Returns

- Validator function for Map instances

(`value`) => [`ValidateCoreReturnType`](../wiki/Interface.ValidateCoreReturnType)\<`Map`\<`K`, `V`\>\>
