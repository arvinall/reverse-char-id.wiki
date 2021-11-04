# Module: id

## Table of contents

### Functions

- [codeRangeIsReverse](../wiki/id#coderangeisreverse)
- [generateNextID](../wiki/id#generatenextid)
- [getCharCodeRange](../wiki/id#getcharcoderange)
- [getFirstCodeRangesChar](../wiki/id#getfirstcoderangeschar)
- [getLastCodeRangesChar](../wiki/id#getlastcoderangeschar)
- [getNextCodeRangesChar](../wiki/id#getnextcoderangeschar)

## Functions

### codeRangeIsReverse

▸ **codeRangeIsReverse**(`codeRange`): `boolean`

Check codeRange is in reverse order or not

**`example`**
```typescript
const a_to_z: CodeRange = [97, 122]
const z_to_a: CodeRange = [...a_to_z].reverse()

console.log(codeRangeIsReverse(a_to_z)) // false
console.log(codeRangeIsReverse(z_to_a)) // true
```

#### Parameters

| Name | Type |
| :------ | :------ |
| `codeRange` | [`CodeRange`](../wiki/index#coderange) |

#### Returns

`boolean`

#### Defined in

[id.ts:45](https://github.com/arvinall/reverse-char-id/blob/8d97997/src/id.ts#L45)

___

### generateNextID

▸ **generateNextID**(`options`): `string`

**`example`**
```typescript
const codeRanges: CodeRange = [
  [48, 57], // 0 to 9
  [122, 97] // z to a
]

console.log(generateNextID({ codeRanges, lastID: '' })) // 0

console.log(generateNextID({ codeRanges, lastID: '9' })) // z
console.log(generateNextID({ codeRanges, lastID: '0z' })) // 0y

console.log(generateNextID({ codeRanges, lastID: 'a' })) // 00
console.log(generateNextID({ codeRanges, lastID: 'aa' })) // 000
```

#### Parameters

| Name | Type |
| :------ | :------ |
| `options` | `Object` |
| `options.codeRanges` | [`CodeRange`](../wiki/index#coderange)[] |
| `options.lastID` | `string` |

#### Returns

`string`

Next ID based on codeRanges and lastID

#### Defined in

[id.ts:138](https://github.com/arvinall/reverse-char-id/blob/8d97997/src/id.ts#L138)

___

### getCharCodeRange

▸ **getCharCodeRange**(`char`, `codeRanges`): [`CodeRange`](../wiki/index#coderange) \| `undefined`

**`example`**
```typescript
const zero_to_nine: CodeRange = [48, 57]
const z_to_a: CodeRange = [122, 97]

const codeRanges: CodeRange[] = [zero_to_nine, z_to_a]

console.log(getCharCodeRange('4', codeRanges) === zero_to_nine) // true
console.log(getCharCodeRange('m', codeRanges) === z_to_a) // true
```

#### Parameters

| Name | Type |
| :------ | :------ |
| `char` | `string` |
| `codeRanges` | [`CodeRange`](../wiki/index#coderange)[] |

#### Returns

[`CodeRange`](../wiki/index#coderange) \| `undefined`

codeRange that contain target character

#### Defined in

[id.ts:63](https://github.com/arvinall/reverse-char-id/blob/8d97997/src/id.ts#L63)

___

### getFirstCodeRangesChar

▸ **getFirstCodeRangesChar**(`codeRanges`): `string`

**`example`**
```typescript
const a_to_z: CodeRange = [97, 122]

console.log(getFirstCodeRangesChar([a_to_z])) // a
```

#### Parameters

| Name | Type |
| :------ | :------ |
| `codeRanges` | [`CodeRange`](../wiki/index#coderange)[] |

#### Returns

`string`

Character of first codePoint in first codeRange

#### Defined in

[id.ts:15](https://github.com/arvinall/reverse-char-id/blob/8d97997/src/id.ts#L15)

___

### getLastCodeRangesChar

▸ **getLastCodeRangesChar**(`codeRanges`): `string`

**`example`**
```typescript
const a_to_z: CodeRange = [97, 122]

console.log(getLastCodeRangesChar([a_to_z])) // z
```

#### Parameters

| Name | Type |
| :------ | :------ |
| `codeRanges` | [`CodeRange`](../wiki/index#coderange)[] |

#### Returns

`string`

Character of last codePoint in last codeRange

#### Defined in

[id.ts:29](https://github.com/arvinall/reverse-char-id/blob/8d97997/src/id.ts#L29)

___

### getNextCodeRangesChar

▸ **getNextCodeRangesChar**(`char`, `codeRanges`): `string`

**`example`**
```typescript
const codeRanges: CodeRange = [
  [48, 57], // 0 to 9
  [122, 97] // z to a
]

console.log(getNextCodeRangesChar('4', codeRanges)) // 5
console.log(getNextCodeRangesChar('9', codeRanges)) // z
console.log(getNextCodeRangesChar('m', codeRanges)) // l
```

#### Parameters

| Name | Type |
| :------ | :------ |
| `char` | `string` |
| `codeRanges` | [`CodeRange`](../wiki/index#coderange)[] |

#### Returns

`string`

Next character based on codeRanges

#### Defined in

[id.ts:97](https://github.com/arvinall/reverse-char-id/blob/8d97997/src/id.ts#L97)
