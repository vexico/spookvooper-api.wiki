# Group Class
Represents a group entity.

## Properties

- [getGroup](https://github.com/vexico/spookvooper-api/wiki/getGroup)  
- [sendCredits](https://github.com/vexico/spookvooper-api/wiki/sendCredits)  
- [doesGroupExist](https://github.com/vexico/spookvooper-api/wiki/doesGroupExist)  
- [getGroupMembers](https://github.com/vexico/spookvooper-api/wiki/getGroupMembers)  
- [hasGroupPermission](https://github.com/vexico/spookvooper-api/wiki/hasGroupPermission)   
- [svid](https://github.com/vexico/spookvooper-api/wiki/groupSVID)  
- [getStockOffers](https://github.com/vexico/spookvooper-api/wiki/getStockOffers)   
- [buyStock](https://github.com/vexico/spookvooper-api/wiki/buyStock)  
- [sellStock](https://github.com/vexico/spookvooper-api/wiki/sellStock)   
- [cancelOffer](https://github.com/vexico/spookvooper-api/wiki/cancelOffer)  

## Examples
The following example demonstrates how to create and use this class.

```js
import { Group } from '@vexico/spookvooperapi'
const group = new Group('g-afe31e8b-c53a-41c8-94db-69fb9c15118a')

group.doesGroupExist() // returns true

group.svid() // returns 'g-afe31e8b-c53a-41c8-94db-69fb9c15118a'
```