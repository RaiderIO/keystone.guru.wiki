# Project Structure

# Constant declaration
Keystone.guru has a lot of constants declared in the code. Such as a constant for each Affix there exists, or for each Faction or Class/Race that one can play. These constants also all live in the database so we can join them together to determine the faction assigned to a route, or what affixes are assigned to it directly. But having to reach the database every time you want to know the ID of an affix (because you only know like a key) is going to be a heavy performance penalty.

## Constant structure
> [!NOTE]  
> Not all elements use this structure due to legacy code, but this is how I want it to be done for new elements. Other elements will be adjusted later when I do a pass for technical debt.

Most (but I guess not all) elements that exist statically in the database (as in, the user cannot change these on the site) have the following structure. Example is for the Awakened Affix. 

* A `key` field which is a textual description of the element: `awakened`.
* A constant in the Model file: `const AFFIX_AWAKENED = 'awakened';`
* An array with this structure:
```
const ALL = [
    self::AFFIX_AWAKENED => <id>, // 1 for example
    ...
];
```

This has the advantage that if we want to reference an ID to an affix we don't have to hit the database. For example, instead of doing this:

```
$this->isAwakened  = $this->season->seasonal_affix_id === Affix::where('key', Affix::AFFIX_AWAKENED)->first()->id;
```

We can now do this:

```
$this->isAwakened  = $this->season->seasonal_affix_id === Affix::ALL[Affix::AFFIX_AWAKENED]
```

This obviously only works if the IDs are static, but for a lot of the static data these IDs _are_ static so we do not need to hit the database for these things. This will prevent unnecessary queries to the database and speed up page loads drastically.
