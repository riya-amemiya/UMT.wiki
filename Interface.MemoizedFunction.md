[umt](../wiki/globals) / MemoizedFunction

# Interface: MemoizedFunction()\<A, R, K\>

Defined in: [Function/memoize.ts:14](https://github.com/riya-amemiya/UMT/blob/c0d41bff3320a46706dcfeba1ffefa32565abfef/package/main/src/Function/memoize.ts#L14)

A memoized function with an exposed cache.

## Type Parameters

### A

`A` *extends* `unknown`[]

### R

`R`

### K

`K` = `unknown`

> **MemoizedFunction**(...`arguments_`): `R`

Defined in: [Function/memoize.ts:15](https://github.com/riya-amemiya/UMT/blob/c0d41bff3320a46706dcfeba1ffefa32565abfef/package/main/src/Function/memoize.ts#L15)

A memoized function with an exposed cache.

## Parameters

### arguments\_

...`A`

## Returns

`R`

## Properties

### cache

> **cache**: `Map`\<`K`, `R`\>

Defined in: [Function/memoize.ts:17](https://github.com/riya-amemiya/UMT/blob/c0d41bff3320a46706dcfeba1ffefa32565abfef/package/main/src/Function/memoize.ts#L17)

The underlying cache Map.
