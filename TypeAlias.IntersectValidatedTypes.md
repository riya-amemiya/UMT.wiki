[umt](../wiki/globals) / IntersectValidatedTypes

# Type Alias: IntersectValidatedTypes\<Vs\>

> **IntersectValidatedTypes**\<`Vs`\> = `Vs` *extends* readonly \[infer Head, `...(infer Tail)`\] ? [`IntersectionExtractValidatedType`](../wiki/TypeAlias.IntersectionExtractValidatedType)\<`Head`\> & `IntersectValidatedTypes`\<`Tail`\> : `unknown`

Defined in: [Validate/object/intersection.ts:27](https://github.com/riya-amemiya/UMT/blob/515c04a267a613cda532de0000f7fc9772ec81f2/package/main/src/Validate/object/intersection.ts#L27)

## Type Parameters

### Vs

`Vs`
