[umt](../wiki/globals) / collectRules

# Function: collectRules()

> **collectRules**(`instance`): `Map`\<`PropertyKey`, [`FieldMeta`](../wiki/Interface.FieldMeta)\>

Defined in: [Decorator/collectRules.ts:28](https://github.com/riya-amemiya/UMT/blob/5c3c1c72f017b68d1682f61639cafd77d8f75e2e/package/main/src/Decorator/collectRules.ts#L28)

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
