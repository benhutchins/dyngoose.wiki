The easiest way to setup local development when working with Dyngoose, or DynamoDB in any capacity, is usually to use their official Docker image; however, Dyngoose supports [local-dynamo](https://www.npmjs.com/package/local-dynamo) just as easily.

You can change the endpoint of DynamoDB by setting the environment variable or setting new connection, So you can install [local-dynamo](https://www.npmjs.com/package/local-dynamo) locally at setup endpoint to local. refer package.json for the detailed how-to

## Amazon official Docker image

[Docker](https://www.docker.com/) is a great tool for running services during develop, and is the recommend way you run a DynamoDB service locally.

https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/DynamoDBLocal.Docker.html

Within your project, you can create a `docker-compose.yml` file and either clone ours or copy the example below.

```yaml
version: "3"

services:
  dynamodb:
    image: amazon/dynamodb-local
    ports:
      - "8000:8000”
    networks:
      - development

  dynamodb-admin:
    image: aaronshaf/dynamodb-admin
    environment:
      AWS_REGION: localhost
      AWS_ACCESS_KEY_ID: abcde
      AWS_SECRET_ACCESS_KEY: abcde
      DYNAMO_ENDPOINT: http://dynamodb:8000
    ports:
      - "8001:8001"
    networks:
      - development

networks:
  development:
```

## dynamo-local

## Amazon official DynamoDB local Java

Amazon provides an official DynamoDB development utility, which the Docker images internally uses as well. It’s a Java application and can be setup easily. Please see Amazon’s guide:

https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/DynamoDBLocal.html