[umt](../wiki/globals) / MemoizedFunction

# Interface: MemoizedFunction()\<A, R, K\>

Defined in: [Function/memoize.ts:18](https://github.com/riya-amemiya/UMT/blob/eca854b047d913cfaafd57c7bb06892a78e2a8f4/package/main/src/Function/memoize.ts#L18)

A memoized function with an exposed cache.

## Type Parameters

### A

`A` *extends* `unknown`[]

### R

`R`

### K

`K` = `unknown`

> **MemoizedFunction**(...`arguments_`): `R`

Defined in: [Function/memoize.ts:19](https://github.com/riya-amemiya/UMT/blob/eca854b047d913cfaafd57c7bb06892a78e2a8f4/package/main/src/Function/memoize.ts#L19)

A memoized function with an exposed cache.

## Parameters

### arguments\_

...`A`

## Returns

`R`

## Properties

### cache

> **cache**: `Map`\<`K`, `R`\>

Defined in: [Function/memoize.ts:23](https://github.com/riya-amemiya/UMT/blob/eca854b047d913cfaafd57c7bb06892a78e2a8f4/package/main/src/Function/memoize.ts#L23)

The underlying cache Map.
