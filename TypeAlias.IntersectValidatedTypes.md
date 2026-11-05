[umt](../wiki/globals) / IntersectValidatedTypes

# Type Alias: IntersectValidatedTypes\<Vs\>

> **IntersectValidatedTypes**\<`Vs`\> = `Vs` *extends* readonly \[infer Head, `...(infer Tail)`\] ? [`IntersectionExtractValidatedType`](../wiki/TypeAlias.IntersectionExtractValidatedType)\<`Head`\> & `IntersectValidatedTypes`\<`Tail`\> : `unknown`

Defined in: [Validate/object/intersection.ts:27](https://github.com/riya-amemiya/UMT/blob/765f4bd7831470d816c3988a7d8c267ad1c3fde6/package/main/src/Validate/object/intersection.ts#L27)

## Type Parameters

### Vs

`Vs`
