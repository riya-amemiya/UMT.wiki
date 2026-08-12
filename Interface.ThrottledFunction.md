[umt](../wiki/globals) / ThrottledFunction

# Interface: ThrottledFunction()\<T\>

Defined in: [Function/throttle.ts:4](https://github.com/riya-amemiya/UMT/blob/7127fa52de4a814fd7c6d624b30bf00de18f8a70/package/main/src/Function/throttle.ts#L4)

A throttled function with a cancel method.

## Type Parameters

### T

`T` *extends* (...`arguments_`) => `unknown`

> **ThrottledFunction**(...`arguments_`): `void`

Defined in: [Function/throttle.ts:7](https://github.com/riya-amemiya/UMT/blob/7127fa52de4a814fd7c6d624b30bf00de18f8a70/package/main/src/Function/throttle.ts#L7)

A throttled function with a cancel method.

## Parameters

### arguments\_

...`Parameters`\<`T`\>

## Returns

`void`

## Properties

### cancel

> **cancel**: () => `void`

Defined in: [Function/throttle.ts:11](https://github.com/riya-amemiya/UMT/blob/7127fa52de4a814fd7c6d624b30bf00de18f8a70/package/main/src/Function/throttle.ts#L11)

Cancels any pending throttled invocation.

#### Returns

`void`
