[umt](../wiki/globals) / MemoizedFunction

# Interface: MemoizedFunction()\<A, R, K\>

Defined in: [Function/memoize.ts:23](https://github.com/riya-amemiya/UMT/blob/8d7532038f8233f6a8dadfbd6d608404c2d720ee/package/main/src/Function/memoize.ts#L23)

A memoized function with an exposed cache.

## Type Parameters

### A

`A` *extends* `unknown`[]

### R

`R`

### K

`K` = `unknown`

> **MemoizedFunction**(...`arguments_`): `R`

Defined in: [Function/memoize.ts:24](https://github.com/riya-amemiya/UMT/blob/8d7532038f8233f6a8dadfbd6d608404c2d720ee/package/main/src/Function/memoize.ts#L24)

A memoized function with an exposed cache.

## Parameters

### arguments\_

...`A`

## Returns

`R`

## Properties

### cache

> **cache**: `Map`\<`K`, `R`\>

Defined in: [Function/memoize.ts:28](https://github.com/riya-amemiya/UMT/blob/8d7532038f8233f6a8dadfbd6d608404c2d720ee/package/main/src/Function/memoize.ts#L28)

The underlying cache Map.
