##### Class: [Group](https://github.com/vexico/spookvooper-api/wiki/Group-Class)

Sells a stock from the group's account.

## Parameters
| Name | Type | Default Value | Comment |
| --- | --- | --- | --- |
| Ticker | string | | The stock's ticker |
| Amount | number | | In credits |
| Price | [CreditAmount](https://github.com/vexico/spookvooper-api/wiki/Type.CreditAmount) | | In credits |
| Auth | [EntityUser](https://github.com/vexico/spookvooper-api/wiki/Interface.EntityUser) |

## Returns
**String**  
A string determining whether the transaction succeeded or failed.

## Example
```js
const group = new Group('g-afe31e8b-c53a-41c8-94db-69fb9c15118a')
group.sellStock('VC', 1, 10, exampleEntity)
```