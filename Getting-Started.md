# Getting Started

## Installation

```bash
npm install crypto-betting-odds
```

## Quick Example

```javascript
const odds = require('crypto-betting-odds');
const american = odds.decimalToAmerican(2.50); // +150
const prob = odds.impliedProbability(2.50); // 40%
const kelly = odds.kellyFraction(0.55, 2.10);
```

## Resources

- [Full API docs](https://github.com/mkleo2731/crypto-betting-odds)
- [Odds Converter](https://coinbetpro.com/tools/odds-converter)
- [Profit Calculator](https://coinbetpro.com/tools/crypto-profit-calculator)
- Guides: [Global](https://coinbetpro.com) | [Nigeria](https://btcgamblepro.com) | [Brazil](https://btcbettingguide.com) | [India](https://bitcoinbetpro.com) | [Vietnam](https://cryptoslotspro.com)
