##### Class: [User](https://github.com/vexico/spookvooper-api/wiki/User-Class)

Cancels a stock buy order.

## Parameters
| Name | Type | Default Value | Comment |
| --- | --- | --- | --- |
| Order ID | number |

## Returns
**String**  
A string determining whether the stock was successfully cancelled or not.

## Example
```js
const user = new User('u-02c977bb-0a6c-4eb2-bfca-5e9101025aaf')
user.cancelOrder(42069)
```