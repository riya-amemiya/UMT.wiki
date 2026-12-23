[umt](../wiki/globals) / Deque

# Class: Deque\<T\>

Defined in: [DataStructure/deque.ts:40](https://github.com/riya-amemiya/UMT/blob/ffc0a29c628aafa57f3be177f601e1084928fabf/package/main/src/DataStructure/deque.ts#L40)

A double-ended queue backed by a growable circular buffer.
Elements can be added and removed at both ends.

## Features
- **pushFront(value)**: Add element to the front
- **pushBack(value)**: Add element to the back
- **popFront()**: Remove and return the front element
- **popBack()**: Remove and return the back element
- **peekFront()**: View the front element without removing
- **peekBack()**: View the back element without removing
- **size**: Get number of elements
- **isEmpty**: Check if deque is empty
- **clear()**: Remove all elements
- **[Symbol.iterator]**: Iterate from front to back

## Time Complexity
- pushFront / pushBack: O(1) amortized
- popFront / popBack: O(1)
- peekFront / peekBack: O(1)
- size / isEmpty: O(1)

## Example

```typescript
const deque = new Deque<number>();
deque.pushBack(2);
deque.pushBack(3);
deque.pushFront(1);

console.log([...deque]); // [1, 2, 3]
console.log(deque.popFront()); // 1
console.log(deque.popBack()); // 3
console.log(deque.size); // 1
```

## Type Parameters

### T

`T`

The type of elements stored in the deque

## Constructors

### Constructor

> **new Deque**\<`T`\>(): `Deque`\<`T`\>

#### Returns

`Deque`\<`T`\>

## Accessors

### isEmpty

#### Get Signature

> **get** **isEmpty**(): `boolean`

Defined in: [DataStructure/deque.ts:85](https://github.com/riya-amemiya/UMT/blob/ffc0a29c628aafa57f3be177f601e1084928fabf/package/main/src/DataStructure/deque.ts#L85)

Checks if the deque is empty.

##### Example

```typescript
const deque = new Deque<string>();
console.log(deque.isEmpty); // true
deque.pushBack("a");
console.log(deque.isEmpty); // false
```

##### Returns

`boolean`

True if the deque is empty, false otherwise

***

### size

#### Get Signature

> **get** **size**(): `number`

Defined in: [DataStructure/deque.ts:70](https://github.com/riya-amemiya/UMT/blob/ffc0a29c628aafa57f3be177f601e1084928fabf/package/main/src/DataStructure/deque.ts#L70)

Returns the number of elements in the deque.

##### Example

```typescript
const deque = new Deque<string>();
deque.pushBack("a");
console.log(deque.size); // 1
```

##### Returns

`number`

The number of elements in the deque

## Methods

### \[iterator\]()

> **\[iterator\]**(): `IterableIterator`\<`T`\>

Defined in: [DataStructure/deque.ts:239](https://github.com/riya-amemiya/UMT/blob/ffc0a29c628aafa57f3be177f601e1084928fabf/package/main/src/DataStructure/deque.ts#L239)

Iterates over the elements from front to back.

#### Returns

`IterableIterator`\<`T`\>

An iterator over the elements

#### Example

```typescript
const deque = new Deque<number>();
deque.pushBack(2);
deque.pushFront(1);
console.log([...deque]); // [1, 2]
```

***

### clear()

> **clear**(): `void`

Defined in: [DataStructure/deque.ts:222](https://github.com/riya-amemiya/UMT/blob/ffc0a29c628aafa57f3be177f601e1084928fabf/package/main/src/DataStructure/deque.ts#L222)

Removes all elements from the deque.

#### Returns

`void`

#### Example

```typescript
const deque = new Deque<number>();
deque.pushBack(1);
deque.clear();
console.log(deque.size); // 0
```

***

### peekBack()

> **peekBack**(): `T` \| `undefined`

Defined in: [DataStructure/deque.ts:205](https://github.com/riya-amemiya/UMT/blob/ffc0a29c628aafa57f3be177f601e1084928fabf/package/main/src/DataStructure/deque.ts#L205)

Returns the back element without removing it.

#### Returns

`T` \| `undefined`

The back element, or undefined if the deque is empty

#### Example

```typescript
const deque = new Deque<number>();
deque.pushBack(1);
deque.pushBack(2);
console.log(deque.peekBack()); // 2
console.log(deque.size); // 2
```

***

### peekFront()

> **peekFront**(): `T` \| `undefined`

Defined in: [DataStructure/deque.ts:188](https://github.com/riya-amemiya/UMT/blob/ffc0a29c628aafa57f3be177f601e1084928fabf/package/main/src/DataStructure/deque.ts#L188)

Returns the front element without removing it.

#### Returns

`T` \| `undefined`

The front element, or undefined if the deque is empty

#### Example

```typescript
const deque = new Deque<number>();
deque.pushBack(1);
deque.pushBack(2);
console.log(deque.peekFront()); // 1
console.log(deque.size); // 2
```

***

### popBack()

> **popBack**(): `T` \| `undefined`

Defined in: [DataStructure/deque.ts:165](https://github.com/riya-amemiya/UMT/blob/ffc0a29c628aafa57f3be177f601e1084928fabf/package/main/src/DataStructure/deque.ts#L165)

Removes and returns the back element.

#### Returns

`T` \| `undefined`

The back element, or undefined if the deque is empty

#### Example

```typescript
const deque = new Deque<number>();
deque.pushBack(1);
deque.pushBack(2);
console.log(deque.popBack()); // 2
console.log(deque.popBack()); // 1
console.log(deque.popBack()); // undefined
```

***

### popFront()

> **popFront**(): `T` \| `undefined`

Defined in: [DataStructure/deque.ts:141](https://github.com/riya-amemiya/UMT/blob/ffc0a29c628aafa57f3be177f601e1084928fabf/package/main/src/DataStructure/deque.ts#L141)

Removes and returns the front element.

#### Returns

`T` \| `undefined`

The front element, or undefined if the deque is empty

#### Example

```typescript
const deque = new Deque<number>();
deque.pushBack(1);
deque.pushBack(2);
console.log(deque.popFront()); // 1
console.log(deque.popFront()); // 2
console.log(deque.popFront()); // undefined
```

***

### pushBack()

> **pushBack**(`value`): `void`

Defined in: [DataStructure/deque.ts:120](https://github.com/riya-amemiya/UMT/blob/ffc0a29c628aafa57f3be177f601e1084928fabf/package/main/src/DataStructure/deque.ts#L120)

Adds an element to the back of the deque.

#### Parameters

##### value

`T`

The value to add

#### Returns

`void`

#### Example

```typescript
const deque = new Deque<number>();
deque.pushBack(1);
deque.pushBack(2);
console.log(deque.peekBack()); // 2
```

***

### pushFront()

> **pushFront**(`value`): `void`

Defined in: [DataStructure/deque.ts:100](https://github.com/riya-amemiya/UMT/blob/ffc0a29c628aafa57f3be177f601e1084928fabf/package/main/src/DataStructure/deque.ts#L100)

Adds an element to the front of the deque.

#### Parameters

##### value

`T`

The value to add

#### Returns

`void`

#### Example

```typescript
const deque = new Deque<number>();
deque.pushFront(2);
deque.pushFront(1);
console.log(deque.peekFront()); // 1
```
