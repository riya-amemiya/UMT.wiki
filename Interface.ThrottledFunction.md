[umt](../wiki/globals) / ThrottledFunction

# Interface: ThrottledFunction()\<T\>

Defined in: [Function/throttle.ts:4](https://github.com/riya-amemiya/UMT/blob/f1c51319cc32c774b828f77fc7d815e1a937bac7/package/main/src/Function/throttle.ts#L4)

A throttled function with a cancel method.

## Type Parameters

### T

`T` *extends* (...`arguments_`) => `unknown`

> **ThrottledFunction**(...`arguments_`): `void`

Defined in: [Function/throttle.ts:7](https://github.com/riya-amemiya/UMT/blob/f1c51319cc32c774b828f77fc7d815e1a937bac7/package/main/src/Function/throttle.ts#L7)

A throttled function with a cancel method.

## Parameters

### arguments\_

...`Parameters`\<`T`\>

## Returns

`void`

## Properties

### cancel

> **cancel**: () => `void`

Defined in: [Function/throttle.ts:9](https://github.com/riya-amemiya/UMT/blob/f1c51319cc32c774b828f77fc7d815e1a937bac7/package/main/src/Function/throttle.ts#L9)

Cancels any pending throttled invocation.

#### Returns

`void`
