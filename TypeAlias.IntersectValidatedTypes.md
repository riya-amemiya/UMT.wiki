[umt](../wiki/globals) / IntersectValidatedTypes

# Type Alias: IntersectValidatedTypes\<Vs\>

> **IntersectValidatedTypes**\<`Vs`\> = `Vs` *extends* readonly \[infer Head, `...(infer Tail)`\] ? [`IntersectionExtractValidatedType`](../wiki/TypeAlias.IntersectionExtractValidatedType)\<`Head`\> & `IntersectValidatedTypes`\<`Tail`\> : `unknown`

Defined in: [Validate/object/intersection.ts:27](https://github.com/riya-amemiya/UMT/blob/f37f69c2b5026fb6cc43b1ea1670ddb45cba59b1/package/main/src/Validate/object/intersection.ts#L27)

## Type Parameters

### Vs

`Vs`
