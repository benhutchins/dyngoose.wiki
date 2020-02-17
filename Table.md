Your data modeling starts with a `Dyngoose.$Table`.

### Options

To start defining your tables, you use the `Dyngoose.$Table` decorator. It accepts a few options you can set on your table. All the options are currently optional, although it is highly recommended you define a `name` for your table, see below.

See [src/metadata/table.ts](https://github.com/benhutchins/dyngoose/blob/master/src/metadata/table.ts) for all the table options.

### Table methods

Each table must extend the `Dyngoose.Table` class.

Lots of documentation exists in code in [`src/table.ts`](https://github.com/benhutchins/dyngoose/blob/master/src/table.ts).

#### Hooks

There are several methods available as hooks if you desire to add additional validation and logic to your table.

Some useful hooks are:

| Hook | Purpose |
|-|-|
| `beforeSave` | Called before a record is saved, you can manipulate the data or perform validation and throw an `Error`. |
| `afterSave` | Called after a record is saved, you could use this to perform logging or analytics. Also consider using a [DynamoDB Stream](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Streams.html). |
| `beforeDelete` | Called before a record is deleted, you can perform validation and prevent accidental deletion. |
| `afterSave` | Called after a record is deleted, you could use this to perform logging or analytics. |

