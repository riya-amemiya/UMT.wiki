[umt](../wiki/globals) / deviationValueSimple

# Function: deviationValueSimple()

## Call Signature

> **deviationValueSimple**(`value`, `averageValue`): `number`

Defined in: [Simple/Math/deviationValueSimple.ts:15](https://github.com/riya-amemiya/UMT/blob/12350fb7e2fc20398d8e22256a4348bb0d73a328/package/main/src/Simple/Math/deviationValueSimple.ts#L15)

Calculate deviation score (T-score)

### Parameters

#### value

`number`

Input value

#### averageValue

`number`[]

Average value or array of values to calculate average from

### Returns

`number`

Deviation score (50 is average, each standard deviation is worth 10 points)

### Examples

```ts
deviationValueSimple(60, 50, 10); // 60 (one standard deviation above mean)
```

```ts
deviationValueSimple(60, [40, 50, 60]); // Calculates using array values
```

## Call Signature

> **deviationValueSimple**(`value`, `averageValue`, `standardDeviationValue`): `number`

Defined in: [Simple/Math/deviationValueSimple.ts:19](https://github.com/riya-amemiya/UMT/blob/12350fb7e2fc20398d8e22256a4348bb0d73a328/package/main/src/Simple/Math/deviationValueSimple.ts#L19)

Calculate deviation score (T-score)

### Parameters

#### value

`number`

Input value

#### averageValue

`number`

Average value or array of values to calculate average from

#### standardDeviationValue

`number`

Standard deviation (optional if averageValue is array)

### Returns

`number`

Deviation score (50 is average, each standard deviation is worth 10 points)

### Examples

```ts
deviationValueSimple(60, 50, 10); // 60 (one standard deviation above mean)
```

```ts
deviationValueSimple(60, [40, 50, 60]); // Calculates using array values
```
