Most of the time, you only need to call `record.save()`, however, sometimes you need to do a bit more.

## `.save([conditions])`

The most common way to save is just to call `record.save()`. Dyngoose will automatically perform an `UpdateItem` operation if it is possible, to only update the attributes you have changed; but if it is a new record it'll perform a `PutItem` operation.

You can optionally pass conditions, which will perform a [Condition Write](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/WorkingWithItems.html#WorkingWithItems.ConditionalUpdate). Conditions use the same syntax as [query filter conditions](https://github.com/benhutchins/dyngoose/wiki/Querying#filter-conditions). Specifying conditions can help avoid race conditions in situations where multiple processes may be updating the same record.

## `Dyngoose.DocumentClient.batchPut`

Perform a batch put of records. This can be used to update or create records in bulk.

```typescript
@Dyngoose.$Table()
class User extends Dyngoose.Table { … }

await User.documentClient.batchPut([
  User.new(…),
  User.new(…)
])
```

## `Dyngoose.Query.PrimaryKey.update`

The `.primaryKey.update` method allows you to perform an `UpdateItem` on a record without loading the record. This can be useful for a lot of operations, but especially when dealing with large amounts of data manipulation.

```
await User.primaryKey.update({
  hash: 'john@example.com', // specify the value for your record's HASH attribute
  // range: … // specify the value for your record's RANGE attribute, required if the table has a range key
  changes: {
    someString: 'maybe',
    someBoolean: false,
  },
})
```
