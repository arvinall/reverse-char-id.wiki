# Class: ReverseCharID

[index](../wiki/index).ReverseCharID

ReverseCharID generate next ID

**`example`**
```typescript
const reverseCharID: ReverseCharID = new ReverseCharID()

console.log(
  `${reverseCharID}`,
  reverseCharID.toString(),
  reverseCharID.toValue(),
  String(reverseCharID)
) // 0 1 2 3
```

```typescript
const reverseCharID: ReverseCharID = new ReverseCharID({
  ranges: [REVERSED_PREDEFINED_RANGES['z to a']],
  lastID: 'm'
})

console.log(
  `${reverseCharID}`,
  reverseCharID.toString(),
  reverseCharID.toValue(),
  String(reverseCharID)
) // l k j i
```

## Table of contents

### Constructors

- [constructor](../wiki/index.ReverseCharID#constructor)

### Properties

- [[toPrimitive]](../wiki/index.ReverseCharID#%5Btoprimitive%5D)
- [toString](../wiki/index.ReverseCharID#tostring)

### Methods

- [toValue](../wiki/index.ReverseCharID#tovalue)

## Constructors

### constructor

• **new ReverseCharID**(`options?`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `options` | [`IReverseCharIDOptions`](../wiki/index.IReverseCharIDOptions) |

#### Defined in

[index.ts:169](https://github.com/arvinall/reverse-char-id/blob/8d97997/src/index.ts#L169)

## Properties

### [toPrimitive]

• **[toPrimitive]**: () => `string`

#### Type declaration

▸ (): `string`

Reference to [toValue](../wiki/index.ReverseCharID#tovalue)

##### Returns

`string`

#### Defined in

[index.ts:185](https://github.com/arvinall/reverse-char-id/blob/8d97997/src/index.ts#L185)

___

### toString

• **toString**: () => `string`

#### Type declaration

▸ (): `string`

Reference to [toValue](../wiki/index.ReverseCharID#tovalue)

##### Returns

`string`

#### Defined in

[index.ts:188](https://github.com/arvinall/reverse-char-id/blob/8d97997/src/index.ts#L188)

## Methods

### toValue

▸ **toValue**(): `string`

#### Returns

`string`

Next ID

#### Defined in

[index.ts:175](https://github.com/arvinall/reverse-char-id/blob/8d97997/src/index.ts#L175)
