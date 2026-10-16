[umt](../wiki/globals) / PickDeepKey

# Type Alias: PickDeepKey\<T\>

> **PickDeepKey**\<`T`\> = keyof `T` *extends* infer K ? `K` *extends* keyof `T` ? `T`\[`K`\] *extends* `object` ? `K` *extends* `string` ? `PickDeepKey`\<`T`\[`K`\]\> *extends* `string` ? `K` \| `` `${K}.${PickDeepKey<T[K]>}` `` : `K` : `never` : `K` : `never` : `never`

Defined in: [types/object/pickDeepKey.ts:1](https://github.com/riya-amemiya/UMT/blob/21e80b3080a2ed4c89a3ee49b78c408644a9f74e/package/main/src/types/object/pickDeepKey.ts#L1)

## Type Parameters

### T

`T` *extends* `object`
