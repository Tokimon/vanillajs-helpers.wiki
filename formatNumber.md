## formatNumber(num[, decCount[, sep[, dec]]])

Formats a number with defined thousand and decimal separator, and a decimal limit  
(eg. 1234.567 -> '1,234.57')

### Parameters

- _num_ (Number) - Number to format
- _decCount_ (Number|String=2) - Decimal limitation expression (see '[limitDecimals](limitDecimals)' for details)
- _sep_ (Char='.') - Thousand separator
- _dec_ (Char=',') - Decimal separator
- **returns** (String) - Formatted number