[umt](../wiki/globals) / Pipe

# Class: Pipe\<T\>

Defined in: [Tool/pipe.ts:8](https://github.com/riya-amemiya/UMT/blob/4f3316e7dd398ae1ea064b4de72ce2678ebe339e/package/main/src/Tool/pipe.ts#L8)

A class to handle pipeline processing
Allows chaining transformations in a fluent interface

## Type Parameters

### T

`T`

Type of the current value

## Constructors

### Constructor

> **new Pipe**\<`T`\>(`value`): `Pipe`\<`T`\>

Defined in: [Tool/pipe.ts:12](https://github.com/riya-amemiya/UMT/blob/4f3316e7dd398ae1ea064b4de72ce2678ebe339e/package/main/src/Tool/pipe.ts#L12)

#### Parameters

##### value

`T`

Current value in the pipe

#### Returns

`Pipe`\<`T`\>

## Methods

### end()

> **end**(): `T`

Defined in: [Tool/pipe.ts:101](https://github.com/riya-amemiya/UMT/blob/4f3316e7dd398ae1ea064b4de72ce2678ebe339e/package/main/src/Tool/pipe.ts#L101)

Terminates the pipeline and returns the final value

#### Returns

`T`

Final result of the pipeline processing

***

### filterResult()

> **filterResult**\<`U`, `E`\>(`predicate`): `Pipe`\<[`Result`](../wiki/TypeAlias.Result)\<`U`, `E`\>\>

Defined in: [Tool/pipe.ts:84](https://github.com/riya-amemiya/UMT/blob/4f3316e7dd398ae1ea064b4de72ce2678ebe339e/package/main/src/Tool/pipe.ts#L84)

Filters the value based on a predicate function
Returns a Result type containing either the filtered value or an error

#### Type Parameters

##### U

`U`

##### E

`E` *extends* `Error` = `Error`

#### Parameters

##### predicate

(`input`) => `input is U`

Condition function that determines if value should be filtered

#### Returns

`Pipe`\<[`Result`](../wiki/TypeAlias.Result)\<`U`, `E`\>\>

New Pipe instance with Result containing filtered value or error

***

### filterStrict()

> **filterStrict**\<`U`\>(`predicate`): `Pipe`\<`U`\>

Defined in: [Tool/pipe.ts:55](https://github.com/riya-amemiya/UMT/blob/4f3316e7dd398ae1ea064b4de72ce2678ebe339e/package/main/src/Tool/pipe.ts#L55)

Strictly filters the value based on a predicate function
Throws an error if the predicate returns false

#### Type Parameters

##### U

`U`

#### Parameters

##### predicate

(`input`) => `input is U`

Condition function that determines if value should be filtered

#### Returns

`Pipe`\<`U`\>

New Pipe instance with filtered value and narrowed type

#### Throws

Error if the predicate returns false

***

### filterWithDefault()

> **filterWithDefault**\<`U`\>(`predicate`, `defaultValue`): `Pipe`\<`U`\>

Defined in: [Tool/pipe.ts:69](https://github.com/riya-amemiya/UMT/blob/4f3316e7dd398ae1ea064b4de72ce2678ebe339e/package/main/src/Tool/pipe.ts#L69)

Filters the value based on a predicate function
Returns a default value if the predicate returns false

#### Type Parameters

##### U

`U`

#### Parameters

##### predicate

(`input`) => `input is U`

Condition function that determines if value should be filtered

##### defaultValue

`U`

Default value to use if predicate returns false

#### Returns

`Pipe`\<`U`\>

New Pipe instance with filtered value or default value

***

### map()

> **map**\<`U`\>(`function_`): `Pipe`\<`U`\>

Defined in: [Tool/pipe.ts:19](https://github.com/riya-amemiya/UMT/blob/4f3316e7dd398ae1ea064b4de72ce2678ebe339e/package/main/src/Tool/pipe.ts#L19)

Applies a transformation function and returns a new Pipe instance

#### Type Parameters

##### U

`U`

#### Parameters

##### function\_

(`input`) => `U`

#### Returns

`Pipe`\<`U`\>

New Pipe instance with transformed value

***

### tap()

> **tap**(`function_`): `Pipe`\<`T`\>

Defined in: [Tool/pipe.ts:43](https://github.com/riya-amemiya/UMT/blob/4f3316e7dd398ae1ea064b4de72ce2678ebe339e/package/main/src/Tool/pipe.ts#L43)

Executes a side effect without changing the value

#### Parameters

##### function\_

(`input`) => `void`

#### Returns

`Pipe`\<`T`\>

Same Pipe instance

***

### when()

> **when**\<`U`\>(`predicate`, `function_`): `Pipe`\<`T` \| `U`\>

Defined in: [Tool/pipe.ts:29](https://github.com/riya-amemiya/UMT/blob/4f3316e7dd398ae1ea064b4de72ce2678ebe339e/package/main/src/Tool/pipe.ts#L29)

Applies a transformation function only if the condition is met

#### Type Parameters

##### U

`U`

#### Parameters

##### predicate

(`input`) => `boolean`

Condition function

##### function\_

(`input`) => `U`

#### Returns

`Pipe`\<`T` \| `U`\>

New Pipe instance with conditionally transformed value
