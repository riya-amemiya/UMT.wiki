[umt](../wiki/globals) / PartialShape

# Type Alias: PartialShape\<T\>

> **PartialShape**\<`T`\> = `{ [K in keyof T]: OptionalValidator<Parameters<T[K]>[0], ReturnType<T[K]> extends { message: string; type: unknown; validate: boolean } ? ReturnType<T[K]> : never> }`

Defined in: [Validate/object/partial.ts:17](https://github.com/riya-amemiya/UMT/blob/2cb22a238a6a468880012f92ba124a3f935f36e7/package/main/src/Validate/object/partial.ts#L17)

## Type Parameters

### T

`T` *extends* [`ObjectShape`](../wiki/Interface.ObjectShape)
