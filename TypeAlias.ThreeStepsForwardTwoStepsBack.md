[umt](../wiki/globals) / ThreeStepsForwardTwoStepsBack

# Type Alias: ThreeStepsForwardTwoStepsBack\<T\>

> **ThreeStepsForwardTwoStepsBack**\<`T`\> = `T` *extends* `1` ? `1` : `T` *extends* `2` ? `2` : `T` *extends* `3` ? `3` : [`Add`](../wiki/TypeAlias.Add)\<`3`, [`Multiply`](../wiki/TypeAlias.Multiply)\<`3`, [`Subtract`](../wiki/TypeAlias.Subtract)\<`T`, `3`\>\>\>

Defined in: [types/joke/threeStepsForwardTwoStepsBack.ts:5](https://github.com/riya-amemiya/UMT/blob/c60cf6f091de5e4ff30b27e2dcc78e55cd4a2052/package/main/src/types/joke/threeStepsForwardTwoStepsBack.ts#L5)

## Type Parameters

### T

`T` *extends* `number`
