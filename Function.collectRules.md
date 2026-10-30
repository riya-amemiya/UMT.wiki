[umt](../wiki/globals) / collectRules

# Function: collectRules()

> **collectRules**(`instance`): `Map`\<`PropertyKey`, [`FieldMeta`](../wiki/Interface.FieldMeta)\>

Defined in: [Decorator/collectRules.ts:11](https://github.com/riya-amemiya/UMT/blob/f8dfe51541b18e339dfbb6838b1922a8ae5f4d3b/package/main/src/Decorator/collectRules.ts#L11)

Collects the field metadata for an instance by walking its prototype
chain. Rules declared on a subclass override rules with the same key on a
base class.

## Parameters

### instance

`object`

The instance to inspect.

## Returns

`Map`\<`PropertyKey`, [`FieldMeta`](../wiki/Interface.FieldMeta)\>

A map of field keys to their merged metadata.
