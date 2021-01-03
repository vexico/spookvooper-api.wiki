# Group Class
Represents a group entity.

## Examples
The following example demonstrates how to create and use this class.

```js
import { Group } from '@vexico/spookvooperapi'
const group = new Group('g-afe31e8b-c53a-41c8-94db-69fb9c15118a')

group.doesGroupExist() // returns true

group.svid() // returns 'g-afe31e8b-c53a-41c8-94db-69fb9c15118a'
```