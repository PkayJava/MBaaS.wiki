### MBaaS
**It provides some common functions that you might need to use for a various purposes**
* `MBaaS.proptLogin()`

### MBaaS.Identity
* `MBaaS.Identity.getUserId()`
* `MBaaS.Identity.getApplicationId()`
* `MBaaS.Identity.getClientId()`
* `MBaaS.Identity.getClientSecret()`
* `MBaaS.Identity.getMobileId()`
* `MBaaS.Identity.getAccessToken()`
* `MBaaS.Identity.getRemoteIp()`
* `MBaaS.Identity.getUserAgent()`
* `MBaaS.Identity.getAppVersion()`
* `MBaaS.Identity.getSDKVersion()`

### DSL
** It is Jooq DSL

### Tables
** It is Your Jooq Tables

### MBaaS.Console
**It provides a possibility to print message into console.**
* `MBaaS.Console.log(message)`
* `MBaaS.Console.log(format, object)`
* `MBaaS.Console.log(format, object1, object2)`
* `MBaaS.Console.log(format, objects...)`
* `MBaaS.Console.debug(message)`
* `MBaaS.Console.debug(format, object)`
* `MBaaS.Console.debug(format, object1, object2)`
* `MBaaS.Console.debug(format, objects...)`
* `MBaaS.Console.trace(message)`
* `MBaaS.Console.trace(format, object)`
* `MBaaS.Console.trace(format, object1, object2)`
* `MBaaS.Console.trace(format, objects...)`
* `MBaaS.Console.warn(message)`
* `MBaaS.Console.warn(format, object)`
* `MBaaS.Console.warn(format, object1, object2)`
* `MBaaS.Console.warn(format, objects...)`

### MBaaS.Database
**It provides a possibility to query any document from database.**
* `MBaaS.Database.uuid()`
* `MBaaS.Database.insert(collectionName, {attribute:value,attribute:value})`
* `MBaaS.Database.insert(ownerUserId, collectionName, {attribute:value})`
* `MBaaS.Database.modify(collectionName, documentId, {attribute:value})`
* `MBaaS.Database.delete(collectionName, documentId)`
* `MBaaS.Database.executeQuery(queryName)`
* `MBaaS.Database.executeQuery(queryName, {name:value})`
* `MBaaS.Database.queryForMap(sql)`
* `MBaaS.Database.queryForMap(sql, {name:value})`
* `MBaaS.Database.queryForList(sql)`
* `MBaaS.Database.queryForList(sql, {name:value})`
* `MBaaS.Database.update(sql)`
* `MBaaS.Database.update(sql, {name:value})`

### MBaaS.Database.Context
** It is DSLContext, where you can use to manipulate your database

### MBaaS.Permission
**It provides a possibility to verify permission**
* `MBaaS.Permission.isAdministratorUser()`
* `MBaaS.Permission.isBackOfficeUser()`
* `MBaaS.Permission.isRegisteredUser()`
* `MBaaS.Permission.isCollectionOwn(collectionName)`
* `MBaaS.Permission.isDocumentOwner(collectionName, documentId)`
* `MBaaS.Permission.hasRole(roleName)`
* `MBaaS.Permission.hasCollectionPermission(collectionId, permission)`
* `MBaaS.Permission.hasDocumentPermission(collectionId, documentId, permission)`