## Deploying Dyngoose into Production

1. `ExampleTable.schema.createCloudFormationResource()` will provide you the CloudFormation template resource.
2. `ExampleTable.schema.migrateTable()` will automatically check for necessary changes and update the table configuration, or creates the table if it does not yet exist.

I recommend you use a CloudFormation template.
