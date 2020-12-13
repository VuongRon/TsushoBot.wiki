### Available commands

* !8ball - Answers questions.
* !alk - Posts a random Alkaizer (approved link resource from the database).
* !cheems - Cheemsburger.
* !coinflip - Decide your fate by flipping a coin.
* !count - Incrementally increases your saved counter, with a chance to hit a critical increment.
* !dice - Dice 1000(0) game. Roll 5 dice, collect points. Player contributing the most points wins.
* !fish - Fisherman simulator.
* !help - The command to show all other commands.
* !patch_notes - Shows the patch notes. Accepts a version as an argument to show a specific release.
* !resource - Add a resource for approval.
* !stats - Shows your randomized stats. Each stat is normally distributed.
* !version - Shows the current TsushoBot version.
* !whitelist - Adds or removes the `whitelisted` flag from a user. Only executable by moderators in a server's text channel.

---

### Available Features

* [RNG Service](##-RNG-Service)
* [Channel Binding](##-Channel-Binding)
* [Global Constants](##-Global-Constants)

---

## RNG Service

A collection of various randomizer functions:

```js
/**
 * Return a random integer between <min> and <max>
 * Right-inclusive by default
 */
getRandomInt(min, max, maxInclusive = true) ...
const number = getRandomInt(0, 100);
```

```js
/**
 * Returns a random object from a weighted list
 *
 * Requires each object in the array to have a `.weight` property
 * @param   {array}     arr   Array of objects, e.g. [{ value: '1', weight: 10 }, { value: '2', weight: 2 }, ...]
 * 
 * @return  {abject}    A random `object` from the passed array
 */
getWeightedRandom(array) ...
// Objects with the biggest weight have the most chances to be picked
// Object's structure does not matter as long as it's an (object) type containing __weight__ property
const objects = [
    { name: "Apple",    weight: 1000    },
    { name: "Banana",   weight: 200     },
    { name: "Pizza",    weight: 50      },
];
const result = getWeightedRandom(objects);
/**
 * Result of 10 calls:
 * { name: 'Banana',    weight: 200     }
 * { name: 'Apple',     weight: 1000    }
 * { name: 'Apple',     weight: 1000    }
 * { name: 'Apple',     weight: 1000    }
 * { name: 'Apple',     weight: 1000    }
 * { name: 'Banana',    weight: 200     }
 * { name: 'Apple',     weight: 1000    }
 * { name: 'Pizza',     weight: 50      }
 * { name: 'Apple',     weight: 1000    }
 * { name: 'Apple',     weight: 1000    }
 */
```

```js
normalDistribution(mean, stdev)
```

```js
logNormalDistribution(mean, stdev)
```

---

## Channel Binding

Channel Binding Service helps avoiding the clutter in general channels. You don't have to create and assign special roles for each command. By default, each new command will be available in every channel. Presence in the `.env` will automatically handle the binding for the specified command

```
Providing an invalid channel ID will prevent the execution of configured command
```

To bind a command to one/multiple channels, simply create a new `.env` key, and append your command name to the key, then right-click the channel name -> Copy ID:

![image](https://user-images.githubusercontent.com/7021295/101995725-983c0f80-3ccc-11eb-88c2-87c1247427bc.png)

```
CHANNEL_BINDING_8BALL = 1234567890
# Multi-binding
CHANNEL_BINDING_8BALL = 01234,56789
```

---

## Global Constants

Create a configuration file for hardcoded values for your commands in one place. 

The files reside under the following directory:

```
config
  |- constants
  |   |- command_name.json
  |   |- [...]
```

Constants are served automatically by the `index` as a part of the `options`. 

Your command can utilize the entire `options` object or, if you are implementing a simple command, you can pass the constants directly to the `embedMessage`

```js
module.exports = {
  name: "!command_name",
  description: "Command description",
  execute(msg, args, options = {}) {
    embedMessage(msg, args, options);
  },
};
```

```js
embedMessage(msg, args, options.constants);
// or
embedMessage(msg, args, options.constants.your_command);
```

Example file structure:

```json
{
  "white": 16777214,
  "black": 0
}
```

Constants usage:

```js
// Assuming we had options passed, we can access the constants in our embed function
const embedMessage = (msg, args, options) => {
  const colors = options.constants.colors;
  [...]
}
```