# RuneScape: Dragonwilds Tools

A reference toolkit for RuneScape: Dragonwilds — item database, XP tables, and NPC data compiled from [dragonwildsguide.com](https://dragonwildsguide.com).

## Features

- **Drop Rate Reference**: Look up drop rates for all items in the game
- **XP Table Calculator**: Calculate XP requirements for any skill level
- **Item Database**: Item database with locations and drop sources

## Links

- **Full Guide & More**: [https://dragonwildsguide.com](https://dragonwildsguide.com)
- **Wiki**: [https://dragonwildsguide.com/wiki](https://dragonwildsguide.com/wiki)

## Installation

```bash
npm install runescape-dragonwilds-tools
```

## Usage

```javascript
const { DROP_RATES, SKILL_LEVELS, getXpForLevel } = require('runescape-dragonwilds-tools');

// Get drop rate for an item
const scaleRate = DROP_RATES.ancient_dragon_scales;

// Get XP for level 99 mining
const mining99 = getXpForLevel(99);
```

## Data Source

Reference data compiled by [dragonwildsguide.com](https://dragonwildsguide.com).

## Contributing

Contributions are welcome! Please open an issue or pull request.

## License

MIT
