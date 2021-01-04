##### Class: [Group](https://github.com/vexico/spookvooper-api/wiki/Group-Class)

Cancels a stock buy order.

## Parameters
| Name | Type | Default Value | Comment |
| --- | --- | --- | --- |
| Order ID | number |
| Auth | [EntityUser](https://github.com/vexico/spookvooper-api/wiki/Interface.EntityUser) |

## Returns
**String**  
A string determining whether the stock was successfully cancelled or not.

## Example
```js
const group = new Group('g-afe31e8b-c53a-41c8-94db-69fb9c15118a')
group.cancelOrder(42069, exampleEntity)
```