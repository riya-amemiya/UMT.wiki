[umt](../wiki/globals) / curry

# Function: curry()

## Call Signature

> **curry**\<`Result`\>(`function_`): () => `Result`

Defined in: [Function/curry.ts:16](https://github.com/riya-amemiya/UMT/blob/765f4bd7831470d816c3988a7d8c267ad1c3fde6/package/main/src/Function/curry.ts#L16)

Curries a function.

### Type Parameters

#### Result

`Result`

### Parameters

#### function\_

() => `Result`

### Returns

The curried function.

() => `Result`

### Example

```ts
// Example with a function that adds three numbers
const add = (a: number, b: number, c: number) => a + b + c;
const curriedAdd = curry(add);

console.log(curriedAdd(1)(2)(3)); // Output: 6
console.log(curriedAdd(1, 2)(3)); // Output: 6
console.log(curriedAdd(1, 2, 3)); // Output: 6
```

## Call Signature

> **curry**\<`Argument1`, `Result`\>(`function_`): (`argument1`) => `Result`

Defined in: [Function/curry.ts:17](https://github.com/riya-amemiya/UMT/blob/765f4bd7831470d816c3988a7d8c267ad1c3fde6/package/main/src/Function/curry.ts#L17)

Curries a function.

### Type Parameters

#### Argument1

`Argument1`

#### Result

`Result`

### Parameters

#### function\_

(`argument1`) => `Result`

### Returns

The curried function.

(`argument1`) => `Result`

### Example

```ts
// Example with a function that adds three numbers
const add = (a: number, b: number, c: number) => a + b + c;
const curriedAdd = curry(add);

console.log(curriedAdd(1)(2)(3)); // Output: 6
console.log(curriedAdd(1, 2)(3)); // Output: 6
console.log(curriedAdd(1, 2, 3)); // Output: 6
```

## Call Signature

> **curry**\<`Argument1`, `Argument2`, `Result`\>(`function_`): \{(`argument1`): (`argument2`) => `Result`; (`argument1`, `argument2`): `Result`; \}

Defined in: [Function/curry.ts:20](https://github.com/riya-amemiya/UMT/blob/765f4bd7831470d816c3988a7d8c267ad1c3fde6/package/main/src/Function/curry.ts#L20)

Curries a function.

### Type Parameters

#### Argument1

`Argument1`

#### Argument2

`Argument2`

#### Result

`Result`

### Parameters

#### function\_

(`argument1`, `argument2`) => `Result`

### Returns

The curried function.

\{(`argument1`): (`argument2`) => `Result`; (`argument1`, `argument2`): `Result`; \}

### Example

```ts
// Example with a function that adds three numbers
const add = (a: number, b: number, c: number) => a + b + c;
const curriedAdd = curry(add);

console.log(curriedAdd(1)(2)(3)); // Output: 6
console.log(curriedAdd(1, 2)(3)); // Output: 6
console.log(curriedAdd(1, 2, 3)); // Output: 6
```

## Call Signature

> **curry**\<`Argument1`, `Argument2`, `Argument3`, `Result`\>(`function_`): \{(`argument1`): \{(`argument2`): (`argument3`) => `Result`; (`argument2`, `argument3`): `Result`; \}; (`argument1`, `argument2`): (`argument3`) => `Result`; (`argument1`, `argument2`, `argument3`): `Result`; \}

Defined in: [Function/curry.ts:26](https://github.com/riya-amemiya/UMT/blob/765f4bd7831470d816c3988a7d8c267ad1c3fde6/package/main/src/Function/curry.ts#L26)

Curries a function.

### Type Parameters

#### Argument1

`Argument1`

#### Argument2

`Argument2`

#### Argument3

`Argument3`

#### Result

`Result`

### Parameters

#### function\_

(`argument1`, `argument2`, `argument3`) => `Result`

### Returns

The curried function.

\{(`argument1`): \{(`argument2`): (`argument3`) => `Result`; (`argument2`, `argument3`): `Result`; \}; (`argument1`, `argument2`): (`argument3`) => `Result`; (`argument1`, `argument2`, `argument3`): `Result`; \}

### Example

```ts
// Example with a function that adds three numbers
const add = (a: number, b: number, c: number) => a + b + c;
const curriedAdd = curry(add);

console.log(curriedAdd(1)(2)(3)); // Output: 6
console.log(curriedAdd(1, 2)(3)); // Output: 6
console.log(curriedAdd(1, 2, 3)); // Output: 6
```

## Call Signature

> **curry**\<`Argument1`, `Argument2`, `Argument3`, `Argument4`, `Result`\>(`function_`): \{(`argument1`): \{(`argument2`): \{(`argument3`): (`argument4`) => `Result`; (`argument3`, `argument4`): `Result`; \}; (`argument2`, `argument3`): (`argument4`) => `Result`; (`argument2`, `argument3`, `argument4`): `Result`; \}; (`argument1`, `argument2`): \{(`argument3`): (`argument4`) => `Result`; (`argument3`, `argument4`): `Result`; \}; (`argument1`, `argument2`, `argument3`): (`argument4`) => `Result`; (`argument1`, `argument2`, `argument3`, `argument4`): `Result`; \}

Defined in: [Function/curry.ts:45](https://github.com/riya-amemiya/UMT/blob/765f4bd7831470d816c3988a7d8c267ad1c3fde6/package/main/src/Function/curry.ts#L45)

Curries a function.

### Type Parameters

#### Argument1

`Argument1`

#### Argument2

`Argument2`

#### Argument3

`Argument3`

#### Argument4

`Argument4`

#### Result

`Result`

### Parameters

#### function\_

(`argument1`, `argument2`, `argument3`, `argument4`) => `Result`

### Returns

The curried function.

\{(`argument1`): \{(`argument2`): \{(`argument3`): (`argument4`) => `Result`; (`argument3`, `argument4`): `Result`; \}; (`argument2`, `argument3`): (`argument4`) => `Result`; (`argument2`, `argument3`, `argument4`): `Result`; \}; (`argument1`, `argument2`): \{(`argument3`): (`argument4`) => `Result`; (`argument3`, `argument4`): `Result`; \}; (`argument1`, `argument2`, `argument3`): (`argument4`) => `Result`; (`argument1`, `argument2`, `argument3`, `argument4`): `Result`; \}

### Example

```ts
// Example with a function that adds three numbers
const add = (a: number, b: number, c: number) => a + b + c;
const curriedAdd = curry(add);

console.log(curriedAdd(1)(2)(3)); // Output: 6
console.log(curriedAdd(1, 2)(3)); // Output: 6
console.log(curriedAdd(1, 2, 3)); // Output: 6
```

## Call Signature

> **curry**\<`Argument1`, `Argument2`, `Argument3`, `Argument4`, `Argument5`, `Result`\>(`function_`): \{(`argument1`): \{(`argument2`): \{(`argument3`): \{(`argument4`): (`argument5`) => `Result`; (`argument4`, `argument5`): `Result`; \}; (`argument3`, `argument4`): (`argument5`) => `Result`; (`argument3`, `argument4`, `argument5`): `Result`; \}; (`argument2`, `argument3`): \{(`argument4`): (`argument5`) => `Result`; (`argument4`, `argument5`): `Result`; \}; (`argument2`, `argument3`, `argument4`): (`argument5`) => `Result`; (`argument2`, `argument3`, `argument4`, `argument5`): `Result`; \}; (`argument1`, `argument2`): \{(`argument3`): \{(`argument4`): (`argument5`) => `Result`; (`argument4`, `argument5`): `Result`; \}; (`argument3`, `argument4`): (`argument5`) => `Result`; (`argument3`, `argument4`, `argument5`): `Result`; \}; (`argument1`, `argument2`, `argument3`): \{(`argument4`): (`argument5`) => `Result`; (`argument4`, `argument5`): `Result`; \}; (`argument1`, `argument2`, `argument3`, `argument4`): (`argument5`) => `Result`; (`argument1`, `argument2`, `argument3`, `argument4`, `argument5`): `Result`; \}

Defined in: [Function/curry.ts:87](https://github.com/riya-amemiya/UMT/blob/765f4bd7831470d816c3988a7d8c267ad1c3fde6/package/main/src/Function/curry.ts#L87)

Curries a function.

### Type Parameters

#### Argument1

`Argument1`

#### Argument2

`Argument2`

#### Argument3

`Argument3`

#### Argument4

`Argument4`

#### Argument5

`Argument5`

#### Result

`Result`

### Parameters

#### function\_

(`argument1`, `argument2`, `argument3`, `argument4`, `argument5`) => `Result`

### Returns

The curried function.

\{(`argument1`): \{(`argument2`): \{(`argument3`): \{(`argument4`): (`argument5`) => `Result`; (`argument4`, `argument5`): `Result`; \}; (`argument3`, `argument4`): (`argument5`) => `Result`; (`argument3`, `argument4`, `argument5`): `Result`; \}; (`argument2`, `argument3`): \{(`argument4`): (`argument5`) => `Result`; (`argument4`, `argument5`): `Result`; \}; (`argument2`, `argument3`, `argument4`): (`argument5`) => `Result`; (`argument2`, `argument3`, `argument4`, `argument5`): `Result`; \}; (`argument1`, `argument2`): \{(`argument3`): \{(`argument4`): (`argument5`) => `Result`; (`argument4`, `argument5`): `Result`; \}; (`argument3`, `argument4`): (`argument5`) => `Result`; (`argument3`, `argument4`, `argument5`): `Result`; \}; (`argument1`, `argument2`, `argument3`): \{(`argument4`): (`argument5`) => `Result`; (`argument4`, `argument5`): `Result`; \}; (`argument1`, `argument2`, `argument3`, `argument4`): (`argument5`) => `Result`; (`argument1`, `argument2`, `argument3`, `argument4`, `argument5`): `Result`; \}

### Example

```ts
// Example with a function that adds three numbers
const add = (a: number, b: number, c: number) => a + b + c;
const curriedAdd = curry(add);

console.log(curriedAdd(1)(2)(3)); // Output: 6
console.log(curriedAdd(1, 2)(3)); // Output: 6
console.log(curriedAdd(1, 2, 3)); // Output: 6
```

## Call Signature

> **curry**\<`Argument1`, `Argument2`, `Argument3`, `Argument4`, `Argument5`, `Argument6`, `Result`\>(`function_`): \{(`argument1`): \{(`argument2`): \{(`argument3`): \{(`argument4`): \{(`argument5`): (`argument6`) => `Result`; (`argument5`, `argument6`): `Result`; \}; (`argument4`, `argument5`): (`argument6`) => `Result`; (`argument4`, `argument5`, `argument6`): `Result`; \}; (`argument3`, `argument4`): \{(`argument5`): (`argument6`) => `Result`; (`argument5`, `argument6`): `Result`; \}; (`argument3`, `argument4`, `argument5`): (`argument6`) => `Result`; (`argument3`, `argument4`, `argument5`, `argument6`): `Result`; \}; (`argument2`, `argument3`): \{(`argument4`): \{(`argument5`): (`argument6`) => `Result`; (`argument5`, `argument6`): `Result`; \}; (`argument4`, `argument5`): (`argument6`) => `Result`; (`argument4`, `argument5`, `argument6`): `Result`; \}; (`argument2`, `argument3`, `argument4`): \{(`argument5`): (`argument6`) => `Result`; (`argument5`, `argument6`): `Result`; \}; (`argument2`, `argument3`, `argument4`, `argument5`): (`argument6`) => `Result`; (`argument2`, `argument3`, `argument4`, `argument5`, `argument6`): `Result`; \}; (`argument1`, `argument2`): \{(`argument3`): \{(`argument4`): \{(`argument5`): (`argument6`) => `Result`; (`argument5`, `argument6`): `Result`; \}; (`argument4`, `argument5`): (`argument6`) => `Result`; (`argument4`, `argument5`, `argument6`): `Result`; \}; (`argument3`, `argument4`): \{(`argument5`): (`argument6`) => `Result`; (`argument5`, `argument6`): `Result`; \}; (`argument3`, `argument4`, `argument5`): (`argument6`) => `Result`; (`argument3`, `argument4`, `argument5`, `argument6`): `Result`; \}; (`argument1`, `argument2`, `argument3`): \{(`argument4`): \{(`argument5`): (`argument6`) => `Result`; (`argument5`, `argument6`): `Result`; \}; (`argument4`, `argument5`): (`argument6`) => `Result`; (`argument4`, `argument5`, `argument6`): `Result`; \}; (`argument1`, `argument2`, `argument3`, `argument4`): \{(`argument5`): (`argument6`) => `Result`; (`argument5`, `argument6`): `Result`; \}; (`argument1`, `argument2`, `argument3`, `argument4`, `argument5`): (`argument6`) => `Result`; (`argument1`, `argument2`, `argument3`, `argument4`, `argument5`, `argument6`): `Result`; \}

Defined in: [Function/curry.ts:182](https://github.com/riya-amemiya/UMT/blob/765f4bd7831470d816c3988a7d8c267ad1c3fde6/package/main/src/Function/curry.ts#L182)

Curries a function.

### Type Parameters

#### Argument1

`Argument1`

#### Argument2

`Argument2`

#### Argument3

`Argument3`

#### Argument4

`Argument4`

#### Argument5

`Argument5`

#### Argument6

`Argument6`

#### Result

`Result`

### Parameters

#### function\_

(`argument1`, `argument2`, `argument3`, `argument4`, `argument5`, `argument6`) => `Result`

### Returns

The curried function.

\{(`argument1`): \{(`argument2`): \{(`argument3`): \{(`argument4`): \{(`argument5`): (`argument6`) => `Result`; (`argument5`, `argument6`): `Result`; \}; (`argument4`, `argument5`): (`argument6`) => `Result`; (`argument4`, `argument5`, `argument6`): `Result`; \}; (`argument3`, `argument4`): \{(`argument5`): (`argument6`) => `Result`; (`argument5`, `argument6`): `Result`; \}; (`argument3`, `argument4`, `argument5`): (`argument6`) => `Result`; (`argument3`, `argument4`, `argument5`, `argument6`): `Result`; \}; (`argument2`, `argument3`): \{(`argument4`): \{(`argument5`): (`argument6`) => `Result`; (`argument5`, `argument6`): `Result`; \}; (`argument4`, `argument5`): (`argument6`) => `Result`; (`argument4`, `argument5`, `argument6`): `Result`; \}; (`argument2`, `argument3`, `argument4`): \{(`argument5`): (`argument6`) => `Result`; (`argument5`, `argument6`): `Result`; \}; (`argument2`, `argument3`, `argument4`, `argument5`): (`argument6`) => `Result`; (`argument2`, `argument3`, `argument4`, `argument5`, `argument6`): `Result`; \}; (`argument1`, `argument2`): \{(`argument3`): \{(`argument4`): \{(`argument5`): (`argument6`) => `Result`; (`argument5`, `argument6`): `Result`; \}; (`argument4`, `argument5`): (`argument6`) => `Result`; (`argument4`, `argument5`, `argument6`): `Result`; \}; (`argument3`, `argument4`): \{(`argument5`): (`argument6`) => `Result`; (`argument5`, `argument6`): `Result`; \}; (`argument3`, `argument4`, `argument5`): (`argument6`) => `Result`; (`argument3`, `argument4`, `argument5`, `argument6`): `Result`; \}; (`argument1`, `argument2`, `argument3`): \{(`argument4`): \{(`argument5`): (`argument6`) => `Result`; (`argument5`, `argument6`): `Result`; \}; (`argument4`, `argument5`): (`argument6`) => `Result`; (`argument4`, `argument5`, `argument6`): `Result`; \}; (`argument1`, `argument2`, `argument3`, `argument4`): \{(`argument5`): (`argument6`) => `Result`; (`argument5`, `argument6`): `Result`; \}; (`argument1`, `argument2`, `argument3`, `argument4`, `argument5`): (`argument6`) => `Result`; (`argument1`, `argument2`, `argument3`, `argument4`, `argument5`, `argument6`): `Result`; \}

### Example

```ts
// Example with a function that adds three numbers
const add = (a: number, b: number, c: number) => a + b + c;
const curriedAdd = curry(add);

console.log(curriedAdd(1)(2)(3)); // Output: 6
console.log(curriedAdd(1, 2)(3)); // Output: 6
console.log(curriedAdd(1, 2, 3)); // Output: 6
```
