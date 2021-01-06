##### Class: [User](https://github.com/vexico/spookvooper-api/wiki/User-Class)

Sends credits to an entity.

## Parameters
| Name | Type | Default Value | Comment |
| --- | --- | --- | --- |
| Amount | [CreditAmount](https://github.com/vexico/spookvooper-api/wiki/Type.CreditAmount) | | In credits |
| To | [PaymentEntity](https://github.com/vexico/spookvooper-api/wiki/Type.PaymentEntity) |
| Reason | string |

## Returns
**Object**  
It returns a [ReturnedTransaction](https://github.com/vexico/spookvooper-api/wiki/Interface.ReturnedTransaction).

## Example
```js
const user = new User('u-02c977bb-0a6c-4eb2-bfca-5e9101025aaf')
user.sendCredits(420, 'g-afe31e8b-c53a-41c8-94db-69fb9c15118a', 'nicer number')
```