[umt](../wiki/globals) / collectRules

# Function: collectRules()

> **collectRules**(`instance`): `Map`\<`PropertyKey`, [`FieldMeta`](../wiki/Interface.FieldMeta)\>

Defined in: [Decorator/collectRules.ts:11](https://github.com/riya-amemiya/UMT/blob/f37f69c2b5026fb6cc43b1ea1670ddb45cba59b1/package/main/src/Decorator/collectRules.ts#L11)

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
