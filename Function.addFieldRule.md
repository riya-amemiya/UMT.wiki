[umt](../wiki/globals) / addFieldRule

# Function: addFieldRule()

> **addFieldRule**(`target`, `propertyKey`, `rule`): `void`

Defined in: [Decorator/addFieldRule.ts:10](https://github.com/riya-amemiya/UMT/blob/6aa78bf7b3d7330021c33c4def64b51543828112/package/main/src/Decorator/addFieldRule.ts#L10)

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
