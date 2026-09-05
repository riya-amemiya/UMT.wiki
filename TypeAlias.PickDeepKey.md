[umt](../wiki/globals) / PickDeepKey

# Type Alias: PickDeepKey\<T\>

> **PickDeepKey**\<`T`\> = keyof `T` *extends* infer K ? `K` *extends* keyof `T` ? `T`\[`K`\] *extends* `object` ? `K` *extends* `string` ? `PickDeepKey`\<`T`\[`K`\]\> *extends* `string` ? `K` \| `` `${K}.${PickDeepKey<T[K]>}` `` : `K` : `never` : `K` : `never` : `never`

Defined in: [types/object/pickDeepKey.ts:1](https://github.com/riya-amemiya/UMT/blob/70f342cef70fbf31888075901a96bc32b0bdfc95/package/main/src/types/object/pickDeepKey.ts#L1)

## Type Parameters

### T

`T` *extends* `object`
