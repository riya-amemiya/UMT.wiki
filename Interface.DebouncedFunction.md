[umt](../wiki/globals) / DebouncedFunction

# Interface: DebouncedFunction()\<T\>

Defined in: [Function/debounce.ts:18](https://github.com/riya-amemiya/UMT/blob/8e280225c278e4362e398371881a4664d4bdac06/package/main/src/Function/debounce.ts#L18)

A debounced function with a cancel method.

## Type Parameters

### T

`T` *extends* (...`arguments_`) => `unknown`

> **DebouncedFunction**(...`arguments_`): `void`

Defined in: [Function/debounce.ts:21](https://github.com/riya-amemiya/UMT/blob/8e280225c278e4362e398371881a4664d4bdac06/package/main/src/Function/debounce.ts#L21)

A debounced function with a cancel method.

## Parameters

### arguments\_

...`Parameters`\<`T`\>

## Returns

`void`

## Properties

### cancel

> **cancel**: () => `void`

Defined in: [Function/debounce.ts:25](https://github.com/riya-amemiya/UMT/blob/8e280225c278e4362e398371881a4664d4bdac06/package/main/src/Function/debounce.ts#L25)

Cancels any pending debounced invocation.

#### Returns

`void`
