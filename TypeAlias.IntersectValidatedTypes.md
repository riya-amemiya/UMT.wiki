[umt](../wiki/globals) / IntersectValidatedTypes

# Type Alias: IntersectValidatedTypes\<Vs\>

> **IntersectValidatedTypes**\<`Vs`\> = `Vs` *extends* readonly \[infer Head, `...(infer Tail)`\] ? [`IntersectionExtractValidatedType`](../wiki/TypeAlias.IntersectionExtractValidatedType)\<`Head`\> & `IntersectValidatedTypes`\<`Tail`\> : `unknown`

Defined in: [Validate/object/intersection.ts:27](https://github.com/riya-amemiya/UMT/blob/98c94577ded278a7d31379e1d80499b366b4a8e4/package/main/src/Validate/object/intersection.ts#L27)

## Type Parameters

### Vs

`Vs`
