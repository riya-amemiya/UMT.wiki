[umt](../wiki/globals) / DebouncedFunction

# Interface: DebouncedFunction()\<T\>

Defined in: [Function/debounce.ts:14](https://github.com/riya-amemiya/UMT/blob/b515086ce31c2138236c62e4601e455b29eeb8cb/package/main/src/Function/debounce.ts#L14)

A debounced function with a cancel method.

## Type Parameters

### T

`T` *extends* (...`arguments_`) => `unknown`

> **DebouncedFunction**(...`arguments_`): `void`

Defined in: [Function/debounce.ts:17](https://github.com/riya-amemiya/UMT/blob/b515086ce31c2138236c62e4601e455b29eeb8cb/package/main/src/Function/debounce.ts#L17)

A debounced function with a cancel method.

## Parameters

### arguments\_

...`Parameters`\<`T`\>

## Returns

`void`

## Properties

### cancel

> **cancel**: () => `void`

Defined in: [Function/debounce.ts:19](https://github.com/riya-amemiya/UMT/blob/b515086ce31c2138236c62e4601e455b29eeb8cb/package/main/src/Function/debounce.ts#L19)

Cancels any pending debounced invocation.

#### Returns

`void`
