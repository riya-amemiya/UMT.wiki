[umt](../wiki/globals) / ThrottledFunction

# Interface: ThrottledFunction()\<T\>

Defined in: [Function/throttle.ts:4](https://github.com/riya-amemiya/UMT/blob/3b3c0e908da2c121cf2d3c2ee52f05133085b1c8/package/main/src/Function/throttle.ts#L4)

A throttled function with cancel, flush and pending methods.

## Type Parameters

### T

`T` *extends* (...`arguments_`) => `unknown`

> **ThrottledFunction**(...`arguments_`): `void`

Defined in: [Function/throttle.ts:7](https://github.com/riya-amemiya/UMT/blob/3b3c0e908da2c121cf2d3c2ee52f05133085b1c8/package/main/src/Function/throttle.ts#L7)

A throttled function with cancel, flush and pending methods.

## Parameters

### arguments\_

...`Parameters`\<`T`\>

## Returns

`void`

## Properties

### cancel

> **cancel**: () => `void`

Defined in: [Function/throttle.ts:11](https://github.com/riya-amemiya/UMT/blob/3b3c0e908da2c121cf2d3c2ee52f05133085b1c8/package/main/src/Function/throttle.ts#L11)

Cancels any pending throttled invocation.

#### Returns

`void`

***

### flush

> **flush**: () => `void`

Defined in: [Function/throttle.ts:16](https://github.com/riya-amemiya/UMT/blob/3b3c0e908da2c121cf2d3c2ee52f05133085b1c8/package/main/src/Function/throttle.ts#L16)

Immediately runs the pending trailing invocation, if any, and clears the
timer. Does nothing when no trailing invocation is pending.

#### Returns

`void`

***

### pending

> **pending**: () => `boolean`

Defined in: [Function/throttle.ts:20](https://github.com/riya-amemiya/UMT/blob/3b3c0e908da2c121cf2d3c2ee52f05133085b1c8/package/main/src/Function/throttle.ts#L20)

Returns whether a trailing throttled invocation is currently pending.

#### Returns

`boolean`
