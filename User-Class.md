Represents a user entity.

## Methods
- [buyStock](https://github.com/vexico/spookvooper-api/wiki/User.buyStock-Method)  
- [cancelOffer](https://github.com/vexico/spookvooper-api/wiki/User.cancelOffer-Method)  
- [getBalance](https://github.com/vexico/spookvooper-api/wiki/User.doesGroupExist-Method)  
- [getDaysSinceLastMove](https://github.com/vexico/spookvooper-api/wiki/User.svid)  
- [getDiscordRoles](https://github.com/vexico/spookvooper-api/wiki/User.hasGroupPermission)   
- [getStockOffers](https://github.com/vexico/spookvooper-api/wiki/User.getStockOffers)   
- [getUser](https://github.com/vexico/spookvooper-api/wiki/User.getGroup-Method)  
- [getUsername](https://github.com/vexico/spookvooper-api/wiki/User.sendCredits-Method)  
- [hasDiscordRole](https://github.com/vexico/spookvooper-api/wiki/User.getGroupMembers-Method)  
- [hasFossPp](https://github.com/vexico/spookvooper-api/wiki/User.cancelOffer-Method)  
- [sellStock](https://github.com/vexico/spookvooper-api/wiki/User.sellStock) 
- [sendCredits](https://github.com/vexico/spookvooper-api/wiki/User.getStockOffers)

## Properties
- [apikey](https://github.com/vexico/spookvooper-api/wiki/User.cancelOffer-Property)  
- [svid](https://github.com/vexico/spookvooper-api/wiki/User.cancelOffer-Property)  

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