[umt](../wiki/globals) / DebouncedFunction

# Interface: DebouncedFunction()\<T\>

Defined in: [Function/debounce.ts:18](https://github.com/riya-amemiya/UMT/blob/b7d073898fe861eda1ade4355b64e9df7a4cce76/package/main/src/Function/debounce.ts#L18)

A debounced function with cancel, flush and pending methods.

## Type Parameters

### T

`T` *extends* (...`arguments_`) => `unknown`

> **DebouncedFunction**(...`arguments_`): `void`

Defined in: [Function/debounce.ts:21](https://github.com/riya-amemiya/UMT/blob/b7d073898fe861eda1ade4355b64e9df7a4cce76/package/main/src/Function/debounce.ts#L21)

A debounced function with cancel, flush and pending methods.

## Parameters

### arguments\_

...`Parameters`\<`T`\>

## Returns

`void`

## Properties

### cancel

> **cancel**: () => `void`

Defined in: [Function/debounce.ts:25](https://github.com/riya-amemiya/UMT/blob/b7d073898fe861eda1ade4355b64e9df7a4cce76/package/main/src/Function/debounce.ts#L25)

Cancels any pending debounced invocation.

#### Returns

`void`

***

### flush

> **flush**: () => `void`

Defined in: [Function/debounce.ts:30](https://github.com/riya-amemiya/UMT/blob/b7d073898fe861eda1ade4355b64e9df7a4cce76/package/main/src/Function/debounce.ts#L30)

Immediately runs the pending trailing invocation, if any, and clears the
timer. Does nothing when no timer is pending.

#### Returns

`void`

***

### pending

> **pending**: () => `boolean`

Defined in: [Function/debounce.ts:34](https://github.com/riya-amemiya/UMT/blob/b7d073898fe861eda1ade4355b64e9df7a4cce76/package/main/src/Function/debounce.ts#L34)

Returns whether a debounce timer is currently pending.

#### Returns

`boolean`
