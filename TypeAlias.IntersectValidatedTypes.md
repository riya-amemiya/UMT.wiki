[umt](../wiki/globals) / IntersectValidatedTypes

# Type Alias: IntersectValidatedTypes\<Vs\>

> **IntersectValidatedTypes**\<`Vs`\> = `Vs` *extends* readonly \[infer Head, `...(infer Tail)`\] ? [`IntersectionExtractValidatedType`](../wiki/TypeAlias.IntersectionExtractValidatedType)\<`Head`\> & `IntersectValidatedTypes`\<`Tail`\> : `unknown`

Defined in: [Validate/object/intersection.ts:27](https://github.com/riya-amemiya/UMT/blob/4a98ccdef4484c71c0a6b49789e55da42f6146e5/package/main/src/Validate/object/intersection.ts#L27)

## Type Parameters

### Vs

`Vs`
