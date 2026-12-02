[umt](../wiki/globals) / collectRules

# Function: collectRules()

> **collectRules**(`instance`): `Map`\<`PropertyKey`, [`FieldMeta`](../wiki/Interface.FieldMeta)\>

Defined in: [Decorator/collectRules.ts:11](https://github.com/riya-amemiya/UMT/blob/5a13243fb1713e28b3a9965733eedb272e2d5a5e/package/main/src/Decorator/collectRules.ts#L11)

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
