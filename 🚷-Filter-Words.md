## Usage

`add` - Add a words to Filter

`remove` - Remove category to Filter

`list` - List all categories

### Add Words

`<category>` - The word category, it will be used in the Moderation Logs

`<strikes>` - The number of strikes the member will receive

`<words...>` - All words. They are administered separately you can include `"` at the beginning of them whenever a member includes her or `\` using regex

### Examples

#### Here are some examples of how to use the command:

```
..filter add bad 1 "fuck" "suck" "dick" "bitch"
```

Filters messages that have those words included.

```
.. filter add links 2 /[-a-zA-Z0-9@:%.+~#=]{1,256}.[a-zA-Z0-9()]{1,6}\b([-a-zA-Z0-9()@:%+.~#?&//=]*)?/
```

Filter messages that match the regex.
