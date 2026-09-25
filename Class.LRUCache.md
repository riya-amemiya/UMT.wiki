[umt](../wiki/globals) / LRUCache

# Class: LRUCache\<K, V\>

Defined in: [DataStructure/lruCache.ts:39](https://github.com/riya-amemiya/UMT/blob/deab51e785273e88088c2d3618bf9ea13556f65b/package/main/src/DataStructure/lruCache.ts#L39)

A Least Recently Used (LRU) cache implementation
using a Map for O(1) get/set operations.

When the cache exceeds its capacity, the least recently used
entry is evicted.

## Features
- **get(key)**: Retrieve a value (moves it to most recently used)
- **set(key, value)**: Insert or update a value
- **has(key)**: Check if a key exists
- **delete(key)**: Remove a specific entry
- **clear()**: Remove all entries
- **size**: Get the number of entries

## Time Complexity
- get: O(1)
- set: O(1)
- has: O(1)
- delete: O(1)

## Example

```typescript
const cache = new LRUCache<string, number>(3);
cache.set("a", 1);
cache.set("b", 2);
cache.set("c", 3);

cache.get("a"); // 1 (moves "a" to most recently used)
cache.set("d", 4); // evicts "b" (least recently used)

cache.has("b"); // false
cache.get("a"); // 1
```

## Type Parameters

### K

`K`

The type of cache keys

### V

`V`

The type of cache values

## Constructors

### Constructor

> **new LRUCache**\<`K`, `V`\>(`capacity`): `LRUCache`\<`K`, `V`\>

Defined in: [DataStructure/lruCache.ts:52](https://github.com/riya-amemiya/UMT/blob/deab51e785273e88088c2d3618bf9ea13556f65b/package/main/src/DataStructure/lruCache.ts#L52)

Creates a new LRUCache instance.

#### Parameters

##### capacity

`number`

The maximum number of entries the cache can hold

#### Returns

`LRUCache`\<`K`, `V`\>

#### Example

```typescript
const cache = new LRUCache<string, number>(100);
```

## Accessors

### size

#### Get Signature

> **get** **size**(): `number`

Defined in: [DataStructure/lruCache.ts:67](https://github.com/riya-amemiya/UMT/blob/deab51e785273e88088c2d3618bf9ea13556f65b/package/main/src/DataStructure/lruCache.ts#L67)

Returns the number of entries in the cache.

##### Example

```typescript
const cache = new LRUCache<string, number>(10);
cache.set("a", 1);
console.log(cache.size); // 1
```

##### Returns

`number`

The current number of cached entries

## Methods

### clear()

> **clear**(): `void`

Defined in: [DataStructure/lruCache.ts:165](https://github.com/riya-amemiya/UMT/blob/deab51e785273e88088c2d3618bf9ea13556f65b/package/main/src/DataStructure/lruCache.ts#L165)

Removes all entries from the cache.

#### Returns

`void`

#### Example

```typescript
const cache = new LRUCache<string, number>(10);
cache.set("a", 1);
cache.set("b", 2);
cache.clear();
console.log(cache.size); // 0
```

***

### delete()

> **delete**(`key`): `boolean`

Defined in: [DataStructure/lruCache.ts:149](https://github.com/riya-amemiya/UMT/blob/deab51e785273e88088c2d3618bf9ea13556f65b/package/main/src/DataStructure/lruCache.ts#L149)

Removes an entry from the cache by key.

#### Parameters

##### key

`K`

The key to remove

#### Returns

`boolean`

True if the entry was found and removed

#### Example

```typescript
const cache = new LRUCache<string, number>(10);
cache.set("a", 1);
cache.delete("a"); // true
cache.delete("b"); // false
```

***

### get()

> **get**(`key`): `V` \| `undefined`

Defined in: [DataStructure/lruCache.ts:84](https://github.com/riya-amemiya/UMT/blob/deab51e785273e88088c2d3618bf9ea13556f65b/package/main/src/DataStructure/lruCache.ts#L84)

Retrieves a value by key and marks it as most recently used.

#### Parameters

##### key

`K`

The key to look up

#### Returns

`V` \| `undefined`

The value if found, or undefined if not in cache

#### Example

```typescript
const cache = new LRUCache<string, number>(10);
cache.set("a", 1);
cache.get("a"); // 1
cache.get("b"); // undefined
```

***

### has()

> **has**(`key`): `boolean`

Defined in: [DataStructure/lruCache.ts:132](https://github.com/riya-amemiya/UMT/blob/deab51e785273e88088c2d3618bf9ea13556f65b/package/main/src/DataStructure/lruCache.ts#L132)

Checks whether a key exists in the cache.
Does not affect the recently-used order.

#### Parameters

##### key

`K`

The key to check

#### Returns

`boolean`

True if the key exists in the cache

#### Example

```typescript
const cache = new LRUCache<string, number>(10);
cache.set("a", 1);
cache.has("a"); // true
cache.has("b"); // false
```

***

### set()

> **set**(`key`, `value`): `void`

Defined in: [DataStructure/lruCache.ts:109](https://github.com/riya-amemiya/UMT/blob/deab51e785273e88088c2d3618bf9ea13556f65b/package/main/src/DataStructure/lruCache.ts#L109)

Inserts or updates a key-value pair.
If the cache is at capacity, the least recently used entry is evicted.

#### Parameters

##### key

`K`

The key to set

##### value

`V`

The value to associate with the key

#### Returns

`void`

#### Example

```typescript
const cache = new LRUCache<string, number>(2);
cache.set("a", 1);
cache.set("b", 2);
cache.set("c", 3); // evicts "a"
```
