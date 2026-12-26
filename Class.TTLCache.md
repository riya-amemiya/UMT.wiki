[umt](../wiki/globals) / TTLCache

# Class: TTLCache\<K, V\>

Defined in: [DataStructure/ttlCache.ts:43](https://github.com/riya-amemiya/UMT/blob/f150f1944cbb36a1d3715d115114023c64a2bb22/package/main/src/DataStructure/ttlCache.ts#L43)

A time-to-live (TTL) cache that automatically expires entries
after a configured duration.

Uses lazy deletion: expired entries are only removed
when accessed via get() or has().

## Features
- **get(key)**: Retrieve a value (returns undefined if expired)
- **set(key, value, ttl?)**: Insert with optional per-entry TTL
- **has(key)**: Check if a non-expired key exists
- **delete(key)**: Remove a specific entry
- **clear()**: Remove all entries
- **size**: Get the number of entries (including expired)

## Example

```typescript
const cache = new TTLCache<string, number>({ defaultTTL: 5000 });
cache.set("a", 1);
cache.get("a"); // 1

// After 5 seconds...
cache.get("a"); // undefined (expired)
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

> **new TTLCache**\<`K`, `V`\>(`options`): `TTLCache`\<`K`, `V`\>

Defined in: [DataStructure/ttlCache.ts:60](https://github.com/riya-amemiya/UMT/blob/f150f1944cbb36a1d3715d115114023c64a2bb22/package/main/src/DataStructure/ttlCache.ts#L60)

Creates a new TTLCache instance.

#### Parameters

##### options

[`TTLCacheOptions`](../wiki/Interface.TTLCacheOptions)

Configuration options for the cache

#### Returns

`TTLCache`\<`K`, `V`\>

#### Example

```typescript
const cache = new TTLCache<string, number>({
  defaultTTL: 60000,
  maxSize: 1000,
});
```

## Accessors

### size

#### Get Signature

> **get** **size**(): `number`

Defined in: [DataStructure/ttlCache.ts:77](https://github.com/riya-amemiya/UMT/blob/f150f1944cbb36a1d3715d115114023c64a2bb22/package/main/src/DataStructure/ttlCache.ts#L77)

Returns the number of entries in the cache
(including potentially expired entries).

##### Example

```typescript
const cache = new TTLCache<string, number>({ defaultTTL: 5000 });
cache.set("a", 1);
console.log(cache.size); // 1
```

##### Returns

`number`

The current number of entries

## Methods

### clear()

> **clear**(): `void`

Defined in: [DataStructure/ttlCache.ts:191](https://github.com/riya-amemiya/UMT/blob/f150f1944cbb36a1d3715d115114023c64a2bb22/package/main/src/DataStructure/ttlCache.ts#L191)

Removes all entries from the cache.

#### Returns

`void`

#### Example

```typescript
const cache = new TTLCache<string, number>({ defaultTTL: 5000 });
cache.set("a", 1);
cache.clear();
console.log(cache.size); // 0
```

***

### delete()

> **delete**(`key`): `boolean`

Defined in: [DataStructure/ttlCache.ts:176](https://github.com/riya-amemiya/UMT/blob/f150f1944cbb36a1d3715d115114023c64a2bb22/package/main/src/DataStructure/ttlCache.ts#L176)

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
const cache = new TTLCache<string, number>({ defaultTTL: 5000 });
cache.set("a", 1);
cache.delete("a"); // true
cache.delete("b"); // false
```

***

### get()

> **get**(`key`): `V` \| `undefined`

Defined in: [DataStructure/ttlCache.ts:94](https://github.com/riya-amemiya/UMT/blob/f150f1944cbb36a1d3715d115114023c64a2bb22/package/main/src/DataStructure/ttlCache.ts#L94)

Retrieves a value by key. Returns undefined if the key
does not exist or has expired.

#### Parameters

##### key

`K`

The key to look up

#### Returns

`V` \| `undefined`

The value if found and not expired, or undefined

#### Example

```typescript
const cache = new TTLCache<string, number>({ defaultTTL: 5000 });
cache.set("a", 1);
cache.get("a"); // 1
```

***

### has()

> **has**(`key`): `boolean`

Defined in: [DataStructure/ttlCache.ts:151](https://github.com/riya-amemiya/UMT/blob/f150f1944cbb36a1d3715d115114023c64a2bb22/package/main/src/DataStructure/ttlCache.ts#L151)

Checks whether a non-expired key exists in the cache.
Removes the entry if it has expired.

#### Parameters

##### key

`K`

The key to check

#### Returns

`boolean`

True if the key exists and has not expired

#### Example

```typescript
const cache = new TTLCache<string, number>({ defaultTTL: 5000 });
cache.set("a", 1);
cache.has("a"); // true
cache.has("b"); // false
```

***

### set()

> **set**(`key`, `value`, `ttl?`): `void`

Defined in: [DataStructure/ttlCache.ts:121](https://github.com/riya-amemiya/UMT/blob/f150f1944cbb36a1d3715d115114023c64a2bb22/package/main/src/DataStructure/ttlCache.ts#L121)

Inserts or updates a key-value pair with an optional TTL override.
If maxSize is configured and the cache is full, the oldest entry
is removed.

#### Parameters

##### key

`K`

The key to set

##### value

`V`

The value to cache

##### ttl?

`number` = `...`

Optional TTL in milliseconds (overrides defaultTTL)

#### Returns

`void`

#### Example

```typescript
const cache = new TTLCache<string, number>({ defaultTTL: 5000 });
cache.set("a", 1);
cache.set("b", 2, 10000); // custom 10s TTL
```
