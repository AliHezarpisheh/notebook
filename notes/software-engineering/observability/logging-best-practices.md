# Logging Best Practices

## Log Aggregation

The idea is to have a single portal for all of the application logs. You don't want to
jump in and out from different servers to find what is failing in the application.

> 🔥 Prune old irrelevant logs. You can use
> [curator](https://github.com/bespokelabsai/curator).

## Write Logs in a Parsable Format

When we write our logs in a parsable format (usually JSON), we trade-off logs
readability with queryable and searchable logs. In most of the production environments,
this trade-off is reasonable.

## Include a Human-Readable Message

‌Beside using a parsable format, use a human-readable message. You can set it as the
`message` value. Usually we have that message in our logger.level argument inside our
code.

```py
logger.info(f"User {user_id} created")
```

## Consistency

## Log on Different Levels

I would also recommend to read:

- [How to Write Good Log Message](./how-to-write-good-log-mesasge.md)
