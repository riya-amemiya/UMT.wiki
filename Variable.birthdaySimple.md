[umt](../wiki/globals) / birthdaySimple

# Variable: birthdaySimple

> `const` **birthdaySimple**: [`BIRTHDAYSIMPLE`](../wiki/TypeAlias.BIRTHDAYSIMPLE)

Defined in: [Simple/Date/birthdaySimple.ts:27](https://github.com/riya-amemiya/UMT/blob/684ca88f8d24e169f1e360c24a3c3e9734b6d88f/package/main/src/Simple/Date/birthdaySimple.ts#L27)

Calculate age from birthdate

## Param

Birthday date in various formats

## Param

Time zone difference in hours (default: 9)

## Returns

Age in years

## Example

```ts
birthdaySimple("2000-01-01");
birthdaySimple("2000:01:01");
birthdaySimple("2000/01/01");
birthdaySimple({ year: 2000, mon: 1, day: 1 });
birthdaySimple(new Date(2000, 0, 1));
```
