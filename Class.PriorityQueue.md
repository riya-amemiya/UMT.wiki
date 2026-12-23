[umt](../wiki/globals) / PriorityQueue

# Class: PriorityQueue\<T\>

Defined in: [DataStructure/priorityQueue.ts:52](https://github.com/riya-amemiya/UMT/blob/d614934f3d63bdb939d7fb2c87b4bd7540a40771/package/main/src/DataStructure/priorityQueue.ts#L52)

A priority queue implementation using a binary heap.
Higher priority values are dequeued first by default. An optional
comparator replaces the ordering, which allows min-heaps and tie-breaking.

## Features
- **enqueue(value, priority)**: Add element with priority
- **enqueueBack(value)**: Add element to the back with lowest priority
- **dequeue()**: Remove and return highest priority element
- **peek()**: View highest priority element without removing
- **peekPriority()**: View highest priority value
- **size**: Get number of elements
- **isEmpty**: Check if queue is empty
- **clear()**: Remove all elements
- **toArray()**: Get all elements as array
- **toArrayWithPriorities()**: Get all elements with priorities

## Time Complexity
- enqueue: O(log n)
- enqueueBack: O(log n), amortized with a comparator
- dequeue: O(log n)
- peek: O(1)
- peekPriority: O(1)

## Examples

```typescript
const queue = new PriorityQueue<string>();
queue.enqueue("low", 1);
queue.enqueue("high", 3);
queue.enqueue("medium", 2);

console.log(queue.dequeue()); // "high"
console.log(queue.dequeue()); // "medium"
console.log(queue.dequeue()); // "low"
```

```typescript
// Initialize with elements
const queue = new PriorityQueue([
  { value: "task1", priority: 1 },
  { value: "task2", priority: 3 },
  { value: "task3", priority: 2 }
]);

console.log(queue.peek()); // "task2"
console.log(queue.peekPriority()); // 3
```

## Type Parameters

### T

`T`

The type of elements stored in the queue

## Constructors

### Constructor

> **new PriorityQueue**\<`T`\>(`initialElements?`, `comparator?`): `PriorityQueue`\<`T`\>

Defined in: [DataStructure/priorityQueue.ts:96](https://github.com/riya-amemiya/UMT/blob/d614934f3d63bdb939d7fb2c87b4bd7540a40771/package/main/src/DataStructure/priorityQueue.ts#L96)

Creates a new PriorityQueue instance.

#### Parameters

##### initialElements?

`object`[]

Optional array of initial elements with priorities

##### comparator?

(`a`, `b`) => `number`

Optional ordering function. A negative return value
means `a` is dequeued before `b`. When omitted, higher priority values are
dequeued first.

#### Returns

`PriorityQueue`\<`T`\>

#### Examples

```typescript
const queue = new PriorityQueue<string>();
// or
const queue = new PriorityQueue([
  { value: "item1", priority: 10 },
  { value: "item2", priority: 5 }
]);
```

```typescript
// Min-heap: lower priority values are dequeued first
const queue = new PriorityQueue<string>(undefined, (a, b) =>
  a.priority - b.priority
);
queue.enqueue("high", 10);
queue.enqueue("low", 1);
console.log(queue.dequeue()); // "low"
```

## Accessors

### isEmpty

#### Get Signature

> **get** **isEmpty**(): `boolean`

Defined in: [DataStructure/priorityQueue.ts:321](https://github.com/riya-amemiya/UMT/blob/d614934f3d63bdb939d7fb2c87b4bd7540a40771/package/main/src/DataStructure/priorityQueue.ts#L321)

Checks if the queue is empty.

##### Example

```typescript
const queue = new PriorityQueue<string>();
console.log(queue.isEmpty); // true
queue.enqueue("item", 1);
console.log(queue.isEmpty); // false
```

##### Returns

`boolean`

True if the queue is empty, false otherwise

***

### size

#### Get Signature

> **get** **size**(): `number`

Defined in: [DataStructure/priorityQueue.ts:306](https://github.com/riya-amemiya/UMT/blob/d614934f3d63bdb939d7fb2c87b4bd7540a40771/package/main/src/DataStructure/priorityQueue.ts#L306)

Returns the number of elements in the queue.

##### Example

```typescript
const queue = new PriorityQueue<string>();
queue.enqueue("item", 1);
console.log(queue.size); // 1
```

##### Returns

`number`

The number of elements in the queue

## Methods

### clear()

> **clear**(): `void`

Defined in: [DataStructure/priorityQueue.ts:456](https://github.com/riya-amemiya/UMT/blob/d614934f3d63bdb939d7fb2c87b4bd7540a40771/package/main/src/DataStructure/priorityQueue.ts#L456)

Removes all elements from the queue.

#### Returns

`void`

#### Example

```typescript
const queue = new PriorityQueue<string>();
queue.enqueue("item1", 1);
queue.enqueue("item2", 2);
console.log(queue.size); // 2
queue.clear();
console.log(queue.size); // 0
console.log(queue.isEmpty); // true
```

***

### dequeue()

> **dequeue**(): `T` \| `undefined`

Defined in: [DataStructure/priorityQueue.ts:398](https://github.com/riya-amemiya/UMT/blob/d614934f3d63bdb939d7fb2c87b4bd7540a40771/package/main/src/DataStructure/priorityQueue.ts#L398)

Removes and returns the element with the highest priority.

#### Returns

`T` \| `undefined`

The element with highest priority, or undefined if queue is empty

#### Example

```typescript
const queue = new PriorityQueue<string>();
queue.enqueue("low", 1);
queue.enqueue("high", 10);
console.log(queue.dequeue()); // "high"
console.log(queue.dequeue()); // "low"
console.log(queue.dequeue()); // undefined
```

***

### enqueue()

> **enqueue**(`value`, `priority`): `void`

Defined in: [DataStructure/priorityQueue.ts:339](https://github.com/riya-amemiya/UMT/blob/d614934f3d63bdb939d7fb2c87b4bd7540a40771/package/main/src/DataStructure/priorityQueue.ts#L339)

Adds an element to the queue with a specified priority.
Higher priority values are dequeued first.

#### Parameters

##### value

`T`

The value to add

##### priority

`number`

The priority value (higher values have higher priority)

#### Returns

`void`

#### Example

```typescript
const queue = new PriorityQueue<string>();
queue.enqueue("low", 1);
queue.enqueue("high", 10);
queue.enqueue("medium", 5);
console.log(queue.dequeue()); // "high"
```

***

### enqueueBack()

> **enqueueBack**(`value`): `void`

Defined in: [DataStructure/priorityQueue.ts:369](https://github.com/riya-amemiya/UMT/blob/d614934f3d63bdb939d7fb2c87b4bd7540a40771/package/main/src/DataStructure/priorityQueue.ts#L369)

Adds an element to the end of the queue with lowest priority.
This element will be dequeued last (FIFO for equal lowest priority).
It is assigned a priority one below the lowest one in the queue, or -1 in
an empty queue, so with a custom comparator its position follows how the
comparator orders that priority.
A minimum that subtracting one does not change (such as -Infinity) is used
as it is.

#### Parameters

##### value

`T`

The value to add

#### Returns

`void`

#### Example

```typescript
const queue = new PriorityQueue<string>();
queue.enqueue("high", 10);
queue.enqueue("medium", 5);
queue.enqueueBack("back1");
queue.enqueueBack("back2");
console.log(queue.dequeue()); // "high"
console.log(queue.dequeue()); // "medium"
console.log(queue.dequeue()); // "back1"
console.log(queue.dequeue()); // "back2"
```

***

### peek()

> **peek**(): `T` \| `undefined`

Defined in: [DataStructure/priorityQueue.ts:424](https://github.com/riya-amemiya/UMT/blob/d614934f3d63bdb939d7fb2c87b4bd7540a40771/package/main/src/DataStructure/priorityQueue.ts#L424)

Returns the element with the highest priority without removing it.

#### Returns

`T` \| `undefined`

The element with highest priority, or undefined if queue is empty

#### Example

```typescript
const queue = new PriorityQueue<string>();
queue.enqueue("low", 1);
queue.enqueue("high", 10);
console.log(queue.peek()); // "high"
console.log(queue.size); // 2 (element not removed)
```

***

### peekPriority()

> **peekPriority**(): `number` \| `undefined`

Defined in: [DataStructure/priorityQueue.ts:439](https://github.com/riya-amemiya/UMT/blob/d614934f3d63bdb939d7fb2c87b4bd7540a40771/package/main/src/DataStructure/priorityQueue.ts#L439)

Returns the priority of the element with the highest priority.

#### Returns

`number` \| `undefined`

The highest priority value, or undefined if queue is empty

#### Example

```typescript
const queue = new PriorityQueue<string>();
queue.enqueue("low", 1);
queue.enqueue("high", 10);
console.log(queue.peekPriority()); // 10
```

***

### toArray()

> **toArray**(): `T`[]

Defined in: [DataStructure/priorityQueue.ts:476](https://github.com/riya-amemiya/UMT/blob/d614934f3d63bdb939d7fb2c87b4bd7540a40771/package/main/src/DataStructure/priorityQueue.ts#L476)

Returns an array of all elements in the queue (without removing them).
The order is not guaranteed to be sorted by priority.

#### Returns

`T`[]

Array of all elements in the queue

#### Example

```typescript
const queue = new PriorityQueue<string>();
queue.enqueue("low", 1);
queue.enqueue("high", 10);
queue.enqueue("medium", 5);
console.log(queue.toArray()); // ["high", "medium", "low"] (order may vary)
```

***

### toArrayWithPriorities()

> **toArrayWithPriorities**(): `object`[]

Defined in: [DataStructure/priorityQueue.ts:493](https://github.com/riya-amemiya/UMT/blob/d614934f3d63bdb939d7fb2c87b4bd7540a40771/package/main/src/DataStructure/priorityQueue.ts#L493)

Returns an array of all elements with their priorities.
The order is not guaranteed to be sorted by priority.

#### Returns

`object`[]

Array of all elements with their priorities

#### Example

```typescript
const queue = new PriorityQueue<string>();
queue.enqueue("low", 1);
queue.enqueue("high", 10);
console.log(queue.toArrayWithPriorities());
// [{ value: "high", priority: 10 }, { value: "low", priority: 1 }] (order may vary)
```
