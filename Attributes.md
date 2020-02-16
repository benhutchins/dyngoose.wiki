## Attributes

| Dyngoose Attribute | DynamoDB type | JavaScript type | Description |
|-|-|-|-|
| `Dyngoose.Attribute.String` | `S` | `string` | Stores string values |
| `Dyngoose.Attribute.Number` | `N` | `number` | Stores number values |
| `Dyngoose.Attribute.Boolean` | `BOOL` | `boolean` | Stores boolean values |
| `Dyngoose.Attribute.Binary` | `B` | `Buffer` | Stores binary values |
| `Dyngoose.Attribute.StringSet` | `SS` | `string[]` | Stores an array of string values |
| `Dyngoose.Attribute.NumberSet` | `NS` | `number[]` | Stores an array of number values |
| `Dyngoose.Attribute.BinarySet` | `BS` | `Buffer[]` | Stores an array of binary values |
| `Dyngoose.Attribute.List` | `L` | `undefined` | Not implemented. |
| `Dyngoose.Attribute.Map` | `M` | `Object` | Stores an object as a DynamoDB Map, allowing for querying and filtering of values within the map. |
| `Dyngoose.Attribute.Any` | `S` | `Object` | Stores an object as a JSON-encoded string in DynamoDB, does not allow querying or filtering of child attributes. |
| `Dyngoose.Attribute.Date` | `S` or `N` | `Date` | Stores a Date value. By default stores values in a ISO 8601 formatted string. You can use options to store values as Unix timestamps. |

### Dyngoose Attribute Types

#### Dyngoose.Attribute.String

The `String` attribute supports additional settings:

```
@Dyngoose.Attribute.String({
  // trims the value before saving
  trim: true,

  // forces the value to lowercase
  lowercase: true,

  // forces the value to uppercase
  uppercase: true,
})
```

These options are also available on the `Dyngoose.Attribute.StringSet` type.

#### Dyngoose.Attribute.Date

The `Date` attribute supports additional settings:

```
@Dyngoose.Attribute.Date({
  // store value as a Unix timestamp number value
  timestamp: true,

  // store only the date, not the time, in a YYYY-MM-DD format
  dateOnly: true,

  // manually specify a desired format for the value, compatible with moment date format support
  format: …,

  // sets the expiration time for this record, see https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/TTL.html
  timeToLive: true,

  // defaults to current time when a new record is created
  nowOnCreate: true,

  // defaults to current time when a record is created or updated
  nowOnUpdate: true,
})
```

### Custom Attribute Types

You can easily define your own attribute type and implement your own handler for transposing the value to and from DynamoDB.

Here is an example:

```typescript
type Value = string
type Metadata = Dyngoose.Metadata.Attribute<string>

export class UUIDAttributeType extends Dyngoose.AttributeType<Value, Metadata> {
  type = Dyngoose.DynamoAttributeType.String // could also use 'S'

  getDefault() {
    return uuid()
  }
}
```

That's a pretty simple example, here's a more complex one:

```typescript
type Value = string
type Metadata = Dyngoose.Metadata.Attribute<string>

export class CustomAttributeType extends Dyngoose.AttributeType<Value, Metadata> {
  type = Dyngoose.DynamoAttributeType.String

  toDynamo(value: Value): DynamoDB.AttributeValue {
    return {
      S: JSON.stringify(value),
    }
  }

  fromDynamo(value: DynamoDB.AttributeValue): Value | null {
    return JSON.parse(value.S as string)
  }
}
```
