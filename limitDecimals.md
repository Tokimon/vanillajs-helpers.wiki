## limitDecimals(num, decCount)

Limit decimals of a floating number to specified length.

### Parameters

- _num_ (Number) - Floating number to limit decimals on
- _decCount_ (Number|String) - Decimal count expression: [\<|\>]?n (eg. \>2 or \<5)
<br><br>
_`\>n`_ : a minimum number of decimals, if the current number of decimals are shorter than the defined length, extra 0 (zeros) will be added.
<br><br>
_`\<n`_ : a maximum number of decimals, longer decimals will be rounded and shortened down to this number.
<br>  
 _`n`_ : match this exact number of decimals, rounding longer decimals and adding extra 0 (zeroes) to shorter ones.

### Usage

```javascript
import limitDecimals from 'vanillajs-helpers/limitDecimals';
```

Minimum number of decimals

```javascript
limitDecimals(12.345678, '>4') // -> 12.345678
limitDecimals(12.34, '>4') // -> 12.3400
```

Maximum number of decimals

```javascript
limitDecimals(12.345678, '<4') // -> 12.3457
limitDecimals(12.34, '<4') // -> 12.34
```

Exact number of decimals

```javascript
limitDecimals(12.345678, 4) // -> 12.3457
limitDecimals(12.34, 4) // -> 12.3400
```