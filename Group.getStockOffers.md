##### Class: [Group](https://github.com/vexico/spookvooper-api/wiki/Group-Class)

Gets an array of all stocks offered by the group.

## Parameters
| Name | Type | Default Value | Comment |
| --- | --- | --- | --- |
| Ticker | string | | The stock's ticker |

## Returns
**Arrary\<Dictionaries>**  
An array of all stock offers from the group.

## Example
```js
const group = new Group('g-afe31e8b-c53a-41c8-94db-69fb9c15118a')
group.getStockOffers('VC') // returns https://api.spookvooper.com/eco/getUserStockOffers?ticker=vc&svid=g-afe31e8b-c53a-41c8-94db-69fb9c15118a
```