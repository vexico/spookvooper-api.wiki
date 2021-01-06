##### Class: [Group](https://github.com/vexico/spookvooper-api/wiki/Group-Class)

Buys a stock using the group's account.

## Parameters
| Name | Type | Default Value | Comment |
| --- | --- | --- | --- |
| Ticker | string | | The stock's ticker |
| Amount | number | | In credits |
| Price | [CreditAmount](https://github.com/vexico/spookvooper-api/wiki/Type.CreditAmount) | | In credits |

## Returns
**String**  
A string determining whether the transaction succeeded or failed.

## Example
```js
const user= new User('u-02c977bb-0a6c-4eb2-bfca-5e9101025aaf')
user.buyStock('VC', 1, 5, exampleEntity)
```