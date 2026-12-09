[umt](../wiki/globals) / collectRules

# Function: collectRules()

> **collectRules**(`instance`): `Map`\<`PropertyKey`, [`FieldMeta`](../wiki/Interface.FieldMeta)\>

Defined in: [Decorator/collectRules.ts:11](https://github.com/riya-amemiya/UMT/blob/1c4ef6bc3b51337cb5e090e135ddbca31e7ce8ee/package/main/src/Decorator/collectRules.ts#L11)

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
