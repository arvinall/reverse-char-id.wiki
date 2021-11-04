# Module: index

## Table of contents

### Classes

- [ReverseCharID](../wiki/index.ReverseCharID)

### Interfaces

- [IPREDEFINED\_RANGES](../wiki/index.IPREDEFINED_RANGES)
- [IREVERSED\_PREDEFINED\_RANGES](../wiki/index.IREVERSED_PREDEFINED_RANGES)
- [IReverseCharIDOptions](../wiki/index.IReverseCharIDOptions)

### Type aliases

- [CharRange](../wiki/index#charrange)
- [CodeRange](../wiki/index#coderange)
- [Range](../wiki/index#range)

### Variables

- [PREDEFINED\_RANGES](../wiki/index#predefined_ranges)
- [REVERSED\_PREDEFINED\_RANGES](../wiki/index#reversed_predefined_ranges)

### Functions

- [rangeToCodeRange](../wiki/index#rangetocoderange)

## Type aliases

### CharRange

Ƭ **CharRange**: [`string`, `string`]

Character range

**`example`**
```typescript
const a_to_z: CharRange = ['a', 'z']
const Z_to_A: CharRange = ['Z', 'A']
```

#### Defined in

[index.ts:18](https://github.com/arvinall/reverse-char-id/blob/8d97997/src/index.ts#L18)

___

### CodeRange

Ƭ **CodeRange**: [`number`, `number`]

CodePoint range

**`example`**
```typescript
const a_to_z: CodeRange = [97, 122]
const Z_to_A: CodeRange = [
  Number(String.prototype.codePointAt.call('Z', 0)),
  Number(String.prototype.codePointAt.call('A', 0))
]
```

#### Defined in

[index.ts:31](https://github.com/arvinall/reverse-char-id/blob/8d97997/src/index.ts#L31)

___

### Range

Ƭ **Range**: [`CharRange`](../wiki/index#charrange) \| [`CodeRange`](../wiki/index#coderange)

Character or codePoint range

**`example`**
```typescript
const a_to_z: Range = [97, 122]
const Z_to_A: Range = ['Z', 'A']
```

#### Defined in

[index.ts:41](https://github.com/arvinall/reverse-char-id/blob/8d97997/src/index.ts#L41)

## Variables

### PREDEFINED\_RANGES

• **PREDEFINED\_RANGES**: [`IPREDEFINED_RANGES`](../wiki/index.IPREDEFINED_RANGES)

Some useful predefined ranges

**`example`**
```typescript
const zero_to_z: Range[] = [
  PREDEFINED_RANGES['0 to 9'],
  PREDEFINED_RANGES['a to z']
]
```

#### Defined in

[index.ts:64](https://github.com/arvinall/reverse-char-id/blob/8d97997/src/index.ts#L64)

___

### REVERSED\_PREDEFINED\_RANGES

• **REVERSED\_PREDEFINED\_RANGES**: [`IREVERSED_PREDEFINED_RANGES`](../wiki/index.IREVERSED_PREDEFINED_RANGES)

Completely reversed version of [PREDEFINED_RANGES](../wiki/index#predefined_ranges)

**`example`**
```typescript
const z_to_zero: Range[] = [
  REVERSED_PREDEFINED_RANGES['z to a'],
  REVERSED_PREDEFINED_RANGES['9 to 0']
]
```

#### Defined in

[index.ts:95](https://github.com/arvinall/reverse-char-id/blob/8d97997/src/index.ts#L95)

## Functions

### rangeToCodeRange

▸ **rangeToCodeRange**(`range`): [`CodeRange`](../wiki/index#coderange)

Convert [Range](../wiki/index#range) to [CodeRange](../wiki/index#coderange)

#### Parameters

| Name | Type |
| :------ | :------ |
| `range` | [`Range`](../wiki/index#range) |

#### Returns

[`CodeRange`](../wiki/index#coderange)

#### Defined in

[index.ts:109](https://github.com/arvinall/reverse-char-id/blob/8d97997/src/index.ts#L109)
