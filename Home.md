# How to start?

```sh
npm i @neisven/double.js
```
----
**How to start interacting with a bot?**
```js
const {DClient} = require("./src/index");
const bot = new DClient({
  token: "",
  prefix: "#"
});

bot.readyCommand({
  code:`$print[Bot loggin as $userTag]`
});

bot.command({
  name: "say",
  code: `
  $delete
  $sendMessage[$message]`
});

bot.command({
  name: "eval",
  code: `$sendMessage[$eval[$message]]`
});

bot.command({
  name: "clear",
  code: `$sendMessage[deleted:  \`$clear[$message;yes]\`]`
});

bot.command({
  name: "mentioned",
  code: `
  $sendMessage[<@$mentioned[$message;yes]> is a bot?: $onlyIf[$isBot[$mentioned[$message;yes]]==true;yes;no]]
  `
});

bot.command({
  name: "username",
  code: `$sendMessage[$username[$mentioned[$message;yes]]]`
});

bot.connect();
```
