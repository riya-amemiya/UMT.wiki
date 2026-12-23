[umt](../wiki/globals) / formatString

# Function: formatString()

## Call Signature

> **formatString**(`template`, `data?`, `options?`): `string`

Defined in: [String/formatString/index.ts:107](https://github.com/riya-amemiya/UMT/blob/ffc0a29c628aafa57f3be177f601e1084928fabf/package/main/src/String/formatString/index.ts#L107)

Replaces placeholders in a template string with specified values.

Supports two modes:
1. **Indexed mode**: Use numbered placeholders like {0}, {1}, {2}...
2. **Named mode**: Use named placeholders with an object like {name}, {age}...

## Advanced Features

### Nested Object Access
Access nested properties using dot notation: `{user.name}`, `{user.address.city}`

### Array Access
Access array elements with brackets: `{items[0]}`, `{users[1].name}`
Supports negative indices: `{items[-1]}` (last element), `{items[-2]}` (second to last)

### Default Values
Provide fallback values using pipe syntax: `{name|Unknown}`, `{age|N/A}`

### Formatters
Apply formatters to values: `{name:upper}`, `{price:currency}`, `{date:date}`

Built-in formatters:
- `upper` - Convert to uppercase
- `lower` - Convert to lowercase
- `currency(locale?, currency?)` - Format as currency (e.g., `{price:currency(ja-JP,JPY)}`)
- `date(locale?, format?)` - Format dates (format: short|medium|long|full|iso|time).
  short, medium, long and full are the `dateStyle` of `Intl.DateTimeFormat`;
  without a format the default date of the locale is used
- `time(locale?)` - Format time
- `number(locale?, minFraction?, maxFraction?)` - Format numbers
- `plural(singular, plural)` - Pluralization (e.g., `{count:plural(item,items)}`)
- `pad(length, char?)` - Pad string/number (e.g., `{id:pad(4,0)}`)

Arguments are trimmed. Quote one to keep its spaces or to pass an empty string:
`{count:plural(" item"," items")}`, `item{count:plural("",s)}`

### Escape Sequences
Use double braces to escape: `{{name}}` renders as literal `{name}`

### Parameters

#### template

`string`

Template string containing placeholders

#### data?

[`FormatData`](../wiki/TypeAlias.FormatData)

Data object for named mode OR first value for indexed mode

#### options?

[`FormatOptions`](../wiki/Interface.FormatOptions)

Options object with custom formatters (named mode only)

### Returns

`string`

String with placeholders replaced with formatted values

### Examples

```ts
// Indexed mode - basic replacement
formatString("Hello, {0}! It's {1} today.", "World", "sunny");
// → "Hello, World! It's sunny today."
```

```ts
// Named mode - object properties
formatString("Hello, {name}! You are {age} years old.", { name: "Alice", age: 25 });
// → "Hello, Alice! You are 25 years old."
```

```ts
// Nested object access
formatString("User: {user.name}, Email: {user.email}", {
  user: { name: "Charlie", email: "charlie@example.com" }
});
// → "User: Charlie, Email: charlie@example.com"
```

```ts
// Array access with negative indices
formatString("First: {items[0]}, Last: {items[-1]}", { items: ["A", "B", "C"] });
// → "First: A, Last: C"
```

```ts
// Default values
formatString("Name: {name|Unknown}, Age: {age|N/A}", { age: 25 });
// → "Name: Unknown, Age: 25"
```

```ts
// Built-in formatters
formatString("Price: {price:currency(ja-JP,JPY)}", { price: 1234 });
// → "Price: ￥1,234"
```

```ts
// Custom formatters
formatString("Reversed: {text:reverse}", { text: "hello" }, {
  formatters: {
    reverse: (value) => String(value).split("").reverse().join("")
  }
});
// → "Reversed: olleh"
```

```ts
// Escape sequences
formatString("Literal {{name}} and value {name}", { name: "Alice" });
// → "Literal {name} and value Alice"
```

## Call Signature

> **formatString**(`template`, ...`values`): `string`

Defined in: [String/formatString/index.ts:112](https://github.com/riya-amemiya/UMT/blob/ffc0a29c628aafa57f3be177f601e1084928fabf/package/main/src/String/formatString/index.ts#L112)

Replaces placeholders in a template string with specified values.

Supports two modes:
1. **Indexed mode**: Use numbered placeholders like {0}, {1}, {2}...
2. **Named mode**: Use named placeholders with an object like {name}, {age}...

## Advanced Features

### Nested Object Access
Access nested properties using dot notation: `{user.name}`, `{user.address.city}`

### Array Access
Access array elements with brackets: `{items[0]}`, `{users[1].name}`
Supports negative indices: `{items[-1]}` (last element), `{items[-2]}` (second to last)

### Default Values
Provide fallback values using pipe syntax: `{name|Unknown}`, `{age|N/A}`

### Formatters
Apply formatters to values: `{name:upper}`, `{price:currency}`, `{date:date}`

Built-in formatters:
- `upper` - Convert to uppercase
- `lower` - Convert to lowercase
- `currency(locale?, currency?)` - Format as currency (e.g., `{price:currency(ja-JP,JPY)}`)
- `date(locale?, format?)` - Format dates (format: short|medium|long|full|iso|time).
  short, medium, long and full are the `dateStyle` of `Intl.DateTimeFormat`;
  without a format the default date of the locale is used
- `time(locale?)` - Format time
- `number(locale?, minFraction?, maxFraction?)` - Format numbers
- `plural(singular, plural)` - Pluralization (e.g., `{count:plural(item,items)}`)
- `pad(length, char?)` - Pad string/number (e.g., `{id:pad(4,0)}`)

Arguments are trimmed. Quote one to keep its spaces or to pass an empty string:
`{count:plural(" item"," items")}`, `item{count:plural("",s)}`

### Escape Sequences
Use double braces to escape: `{{name}}` renders as literal `{name}`

### Parameters

#### template

`string`

Template string containing placeholders

#### values

...[`FormatValue`](../wiki/TypeAlias.FormatValue)[]

### Returns

`string`

String with placeholders replaced with formatted values

### Examples

```ts
// Indexed mode - basic replacement
formatString("Hello, {0}! It's {1} today.", "World", "sunny");
// → "Hello, World! It's sunny today."
```

```ts
// Named mode - object properties
formatString("Hello, {name}! You are {age} years old.", { name: "Alice", age: 25 });
// → "Hello, Alice! You are 25 years old."
```

```ts
// Nested object access
formatString("User: {user.name}, Email: {user.email}", {
  user: { name: "Charlie", email: "charlie@example.com" }
});
// → "User: Charlie, Email: charlie@example.com"
```

```ts
// Array access with negative indices
formatString("First: {items[0]}, Last: {items[-1]}", { items: ["A", "B", "C"] });
// → "First: A, Last: C"
```

```ts
// Default values
formatString("Name: {name|Unknown}, Age: {age|N/A}", { age: 25 });
// → "Name: Unknown, Age: 25"
```

```ts
// Built-in formatters
formatString("Price: {price:currency(ja-JP,JPY)}", { price: 1234 });
// → "Price: ￥1,234"
```

```ts
// Custom formatters
formatString("Reversed: {text:reverse}", { text: "hello" }, {
  formatters: {
    reverse: (value) => String(value).split("").reverse().join("")
  }
});
// → "Reversed: olleh"
```

```ts
// Escape sequences
formatString("Literal {{name}} and value {name}", { name: "Alice" });
// → "Literal {name} and value Alice"
```
