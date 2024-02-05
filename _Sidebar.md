# Function

*Descriptions and additional information are below the example of use.*

## client
`$clientToken`
- usage:
```js
bot.command({
  name: "getToken",
  code: `$sendMessage[Token: $clientToken]`
});
```
`$userTag`
- usage:
```js
bot.command({
  name: "getUserTag",
  code: `$sendMessage[$userTag]`
```
`$ping`
- usage:
```js
bot.command({
  name: "ping",
  code: `$sendMessage[$ping]`
});
```

## user
`$authorID`
- usage:
```js
bot.command({
  name: "authorID",
  code: `$sendMessage[cmd author ID: \`$authorID\`, metion: <@$authorID>]
});
```
`$isBot`
- usage:
```js
bot.command({
  name: "isBot",
  code: `$sendMessage[$isBot[$authorID].]`
});
```
`$mentioned`
- usage:
```js
bot.command({
  name: "$mentioned",
  code: `$sendMessage[Hello, <@$mentioned[$message;yes]>.`
});
```
`$username`
- usage
```js
bot.command({
  name: "username",
  code: `$sendMessage[$username[$mentioned[$message;yes]]]`
```

### Util

`$let`
- usage:
```js
bot.command({
  name: "let",
  code: `
$let[mysecret;iloveneisven]
$sendMessage[You created a new one secret]
`
});
```
`$onlyIf`
- usage:
```js
bot.command({
  name: "onlyif",
  code: `$sendMessage[$onlyIf[$message==true;It true case;It false case]]`
});
```

### Message
`$message`
- usage:
```js
bot.command({
  name: "say",
  code: `$sendMessage[$message]`
});
```
`$delete`
- usage:
```js
bot.command({
  name: "delete",
  code: `
$delete
$sendMessage[This will delete the post by the author of the cmd.]`
});
```
`$clear`
- usage:
```js
bot.command({
  name: "clearChat",
  code: `
$sendMessage[Messages were deleted: $clear[$message;true]]`
});
```

# Description for function.

**... coming soons**
