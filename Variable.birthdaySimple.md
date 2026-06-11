[umt](../wiki/globals) / birthdaySimple

# Variable: birthdaySimple

> `const` **birthdaySimple**: [`BIRTHDAYSIMPLE`](../wiki/TypeAlias.BIRTHDAYSIMPLE)

Defined in: [Simple/Date/birthdaySimple.ts:27](https://github.com/riya-amemiya/UMT/blob/96b1ea6ed35f4fdd0e954671128bebf09f3db2a4/package/main/src/Simple/Date/birthdaySimple.ts#L27)

Calculate age from birthdate

## Param

**birthdays**

Birthday date in various formats

## Param

**timeDifference**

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
