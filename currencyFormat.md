## currencyFormat([thousand])

Creates a function that formats a number to a given currency format (eg. 1000 -> 1.000,00 €)

The template string should be the number 1000 described with before and after symbols (no numbers), a thousand separator and a decimal separator followed by the number of decimals defined with zeroes:  
`[before]1[thou.]000[dec.]00[after]` -> `$ 1,000.00`

### Parameters
- _`thousand`_ (String) - _[default='1.000,00 €']_ Thousand descriptor template
- **returns** (Function) - Funtion that formats a give number into the given currency format

### Usage

Inclusion

```javascript
import currencyFormat from 'vanillajs-helpers/currencyFormat';
```

Format number to USD currency format

```javascript
const usd = currencyFormat('$ 1,000.00');
usd(2345234.678);
// yields '$ 2,345,234.68'
```

Format number to default currency format (euro)

```javascript
const euro = currencyFormat();
euro(2345234.678);
// yields '2.345.234,68 €'
```

Format number to custom currency format

```javascript
const custom = currencyFormat('# 1-000;00 ¤');
custom(2345234.678);
// yields '# 2-345-234;68 ¤'
```

Specifying number of digits

```javascript
const sixdigit= currencyFormat('$ 1,000.000000');
sixdigit(2345234.678);
// yields '$ 2,345,234.678000'

sixdigit(234.12345678);
// yields '$ 234.123457'
```