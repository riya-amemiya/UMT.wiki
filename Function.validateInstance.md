[umt](../wiki/globals) / validateInstance

# Function: validateInstance()

> **validateInstance**\<`T`\>(`instance`): [`Result`](../wiki/TypeAlias.Result)\<`T`, [`ValidationIssue`](../wiki/Interface.ValidationIssue)[]\>

Defined in: [Decorator/validateInstance.ts:33](https://github.com/riya-amemiya/UMT/blob/46c8cbbbce89666762fe25113b4c593f9b9dd3f1/package/main/src/Decorator/validateInstance.ts#L33)

Validates every decorated field of an instance and aggregates the failures.
Reads the rules registered by the field decorators along the prototype
chain, so inherited rules are included.

## Type Parameters

### T

`T` *extends* `object`

The instance type.

## Parameters

### instance

`T`

The object to validate.

## Returns

[`Result`](../wiki/TypeAlias.Result)\<`T`, [`ValidationIssue`](../wiki/Interface.ValidationIssue)[]\>

A success [Result](../wiki/TypeAlias.Result) carrying the instance when every field is
valid, otherwise an error [Result](../wiki/TypeAlias.Result) carrying one issue per failing
field.

## Example

```typescript
class User {
  @IsString name = "alice";
  @IsNumber age = 20;
}
const result = validateInstance(new User());
if (result.type === "error") {
  console.log(result.error);
}
```
