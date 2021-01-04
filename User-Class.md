Represents a user entity.

## Properties

- [getUser](https://github.com/vexico/spookvooper-api/wiki/User.getUser)  
- [getUsername](https://github.com/vexico/spookvooper-api/wiki/User.getUsername)  
- [getBalance](https://github.com/vexico/spookvooper-api/wiki/User.getBalance)  
- [hasDiscordRole](https://github.com/vexico/spookvooper-api/wiki/User.hasDiscordRole)  
- [getDiscordRoles](https://github.com/vexico/spookvooper-api/wiki/User.getDiscordRoles)   
- [getDaysSinceLastMove](https://github.com/vexico/spookvooper-api/wiki/User.getDaysSinceLastMove)  
- [sendCredits](https://github.com/vexico/spookvooper-api/wiki/User.sendCredits)
- [getStockOffers](https://github.com/vexico/spookvooper-api/wiki/User.getStockOffers)   
- [buyStock](https://github.com/vexico/spookvooper-api/wiki/User.buyStock)  
- [sellStock](https://github.com/vexico/spookvooper-api/wiki/User.sellStock)   
- [cancelOffer](https://github.com/vexico/spookvooper-api/wiki/User.cancelOffer)  
- [svid](https://github.com/vexico/spookvooper-api/wiki/User.svid)  
- [apikey](https://github.com/vexico/spookvooper-api/wiki/User.apikey)  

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