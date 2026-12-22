[umt](../wiki/globals) / addFieldRule

# Function: addFieldRule()

> **addFieldRule**(`target`, `propertyKey`, `rule`): `void`

Defined in: [Decorator/addFieldRule.ts:10](https://github.com/riya-amemiya/UMT/blob/9373add8dada5d5cfd8ecb7eadc789a24f8a5817/package/main/src/Decorator/addFieldRule.ts#L10)

Registers a validation rule for a class field.

## Parameters

### target

`object`

The class prototype receiving the rule.

### propertyKey

`PropertyKey`

The field the rule applies to.

### rule

[`FieldRule`](../wiki/Interface.FieldRule)

The rule to register.

## Returns

`void`
