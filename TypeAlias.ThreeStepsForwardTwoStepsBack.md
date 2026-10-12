[umt](../wiki/globals) / ThreeStepsForwardTwoStepsBack

# Type Alias: ThreeStepsForwardTwoStepsBack\<T\>

> **ThreeStepsForwardTwoStepsBack**\<`T`\> = `T` *extends* `1` ? `1` : `T` *extends* `2` ? `2` : `T` *extends* `3` ? `3` : [`Add`](../wiki/TypeAlias.Add)\<`3`, [`Multiply`](../wiki/TypeAlias.Multiply)\<`3`, [`Subtract`](../wiki/TypeAlias.Subtract)\<`T`, `3`\>\>\>

Defined in: [types/joke/threeStepsForwardTwoStepsBack.ts:5](https://github.com/riya-amemiya/UMT/blob/7c7b3100557e9951715a9653b22d7cdb5b835f23/package/main/src/types/joke/threeStepsForwardTwoStepsBack.ts#L5)

## Type Parameters

### T

`T` *extends* `number`
