# Group Class
Represents a group entity.

## Properties

- [getGroup](https://github.com/vexico/spookvooper-api/wiki/Group.getGroup-Method)  
- [sendCredits](https://github.com/vexico/spookvooper-api/wiki/Group.sendCredits-Method)  
- [doesGroupExist](https://github.com/vexico/spookvooper-api/wiki/Group.doesGroupExist-Method)  
- [getGroupMembers](https://github.com/vexico/spookvooper-api/wiki/Group.getGroupMembers-Method)  
- [hasGroupPermission](https://github.com/vexico/spookvooper-api/wiki/Group.hasGroupPermission)   
- [svid](https://github.com/vexico/spookvooper-api/wiki/Group.svid)  
- [getStockOffers](https://github.com/vexico/spookvooper-api/wiki/Group.getStockOffers)   
- [buyStock](https://github.com/vexico/spookvooper-api/wiki/Group.buyStock-Method)  
- [sellStock](https://github.com/vexico/spookvooper-api/wiki/Group.sellStock)   
- [cancelOffer](https://github.com/vexico/spookvooper-api/wiki/Group.cancelOffer-Method)  

## Parameters
| Name | Type | Default Value | Comment |
| --- | --- | --- | --- |
| SVID | string | | The group's SVID |
## Examples
The following example demonstrates how to create and use this class.

```js
import { Group } from '@vexico/spookvooperapi'
const group = new Group('g-afe31e8b-c53a-41c8-94db-69fb9c15118a')

group.doesGroupExist() // returns true

group.svid() // returns 'g-afe31e8b-c53a-41c8-94db-69fb9c15118a'
```
```