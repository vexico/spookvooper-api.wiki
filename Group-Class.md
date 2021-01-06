Represents a group entity.

## Parameters
| Name | Type | Default Value | Comment |
| --- | --- | --- | --- |
| SVID | string | | The group's SVID |

## Methods
- [buyStock](https://github.com/vexico/spookvooper-api/wiki/Group.buyStock-Method)  
- [cancelOffer](https://github.com/vexico/spookvooper-api/wiki/Group.cancelOffer-Method)  
- [doesGroupExist](https://github.com/vexico/spookvooper-api/wiki/Group.doesGroupExist-Method)  
- [getGroup](https://github.com/vexico/spookvooper-api/wiki/Group.getGroup-Method)  
- [getGroupMembers](https://github.com/vexico/spookvooper-api/wiki/Group.getGroupMembers-Method)  
- [hasGroupPermission](https://github.com/vexico/spookvooper-api/wiki/Group.hasGroupPermission-Method)   
- [getStockOffers](https://github.com/vexico/spookvooper-api/wiki/Group.getStockOffers-Method)   
- [sellStock](https://github.com/vexico/spookvooper-api/wiki/Group.sellStock-Method)   
- [sendCredits](https://github.com/vexico/spookvooper-api/wiki/Group.sendCredits-Method)  

## Properties
- [svid](https://github.com/vexico/spookvooper-api/wiki/Group.svid-Property)  

## Example
```js
import { Group } from '@vexico/spookvooperapi'
const group = new Group('g-afe31e8b-c53a-41c8-94db-69fb9c15118a')

Console.log(group.doesGroupExist()) // true
Console.log(group.svid) // 'g-afe31e8b-c53a-41c8-94db-69fb9c15118a'
```