[umt](../wiki/globals) / RetryOptions

# Interface: RetryOptions

Defined in: [Async/retry.ts:3](https://github.com/riya-amemiya/UMT/blob/49fa9dfa0388e069e314ec8f1cdaa023ef94cc3d/package/main/src/Async/retry.ts#L3)

## Properties

### backoff?

> `optional` **backoff?**: `"fixed"` \| `"exponential"` \| `"linear"`

Defined in: [Async/retry.ts:6](https://github.com/riya-amemiya/UMT/blob/49fa9dfa0388e069e314ec8f1cdaa023ef94cc3d/package/main/src/Async/retry.ts#L6)

***

### delay?

> `optional` **delay?**: `number`

Defined in: [Async/retry.ts:5](https://github.com/riya-amemiya/UMT/blob/49fa9dfa0388e069e314ec8f1cdaa023ef94cc3d/package/main/src/Async/retry.ts#L5)

***

### jitter?

> `optional` **jitter?**: `boolean`

Defined in: [Async/retry.ts:7](https://github.com/riya-amemiya/UMT/blob/49fa9dfa0388e069e314ec8f1cdaa023ef94cc3d/package/main/src/Async/retry.ts#L7)

***

### onRetry?

> `optional` **onRetry?**: (`error`, `attempt`) => `void`

Defined in: [Async/retry.ts:9](https://github.com/riya-amemiya/UMT/blob/49fa9dfa0388e069e314ec8f1cdaa023ef94cc3d/package/main/src/Async/retry.ts#L9)

#### Parameters

##### error

`unknown`

##### attempt

`number`

#### Returns

`void`

***

### retries?

> `optional` **retries?**: `number`

Defined in: [Async/retry.ts:4](https://github.com/riya-amemiya/UMT/blob/49fa9dfa0388e069e314ec8f1cdaa023ef94cc3d/package/main/src/Async/retry.ts#L4)

***

### shouldRetry?

> `optional` **shouldRetry?**: (`error`, `attempt`) => `boolean`

Defined in: [Async/retry.ts:8](https://github.com/riya-amemiya/UMT/blob/49fa9dfa0388e069e314ec8f1cdaa023ef94cc3d/package/main/src/Async/retry.ts#L8)

#### Parameters

##### error

`unknown`

##### attempt

`number`

#### Returns

`boolean`

***

### signal?

> `optional` **signal?**: `AbortSignal`

Defined in: [Async/retry.ts:10](https://github.com/riya-amemiya/UMT/blob/49fa9dfa0388e069e314ec8f1cdaa023ef94cc3d/package/main/src/Async/retry.ts#L10)
