Represents a user entity.

## Properties

- [getUser](https://github.com/vexico/spookvooper-api/wiki/User.getGroup-Method)  
- [getUsername](https://github.com/vexico/spookvooper-api/wiki/User.sendCredits-Method)  
- [getBalance](https://github.com/vexico/spookvooper-api/wiki/User.doesGroupExist-Method)  
- [hasDiscordRole](https://github.com/vexico/spookvooper-api/wiki/User.getGroupMembers-Method)  
- [getDiscordRoles](https://github.com/vexico/spookvooper-api/wiki/User.hasGroupPermission)   
- [getDaysSinceLastMove](https://github.com/vexico/spookvooper-api/wiki/User.svid)  
- [sendCredits](https://github.com/vexico/spookvooper-api/wiki/User.getStockOffers)
- [getStockOffers](https://github.com/vexico/spookvooper-api/wiki/User.getStockOffers)   
- [buyStock](https://github.com/vexico/spookvooper-api/wiki/User.buyStock-Method)  
- [sellStock](https://github.com/vexico/spookvooper-api/wiki/User.sellStock)   
- [cancelOffer](https://github.com/vexico/spookvooper-api/wiki/User.cancelOffer-Method)  
- [svid](https://github.com/vexico/spookvooper-api/wiki/User.cancelOffer-Method)  
- [apikey](https://github.com/vexico/spookvooper-api/wiki/User.cancelOffer-Method)  
- [hasFossPp](https://github.com/vexico/spookvooper-api/wiki/User.cancelOffer-Method)  

## Parameters
| Name | Type | Default Value | Comment |
| --- | --- | --- | --- |
| Config | [ConfigUser](https://github.com/vexico/spookvooper-api/wiki/Interface.ConfigUser) |

## Example
```js
import { User } from '@vexico/spookvooperapi'
const user = new User({ svid: 'u-02c977bb-0a6c-4eb2-bfca-5e9101025aaf' })

console.log(user.getUsername()) // 'brendanlane'
console.log(user.svid) // 'u-02c977bb-0a6c-4eb2-bfca-5e9101025aaf'
```