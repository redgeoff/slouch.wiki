Slouch is a JS API for CouchDB that does the heavy lifting.


## Slouch is a good alternative to nano

* You don't have to create an instance for each DB
* Supports native promises
* Supports iterators
* Automatically throttles connections to DB to avoid max_dbs_open errors
* Automatically persists connections with exponential backoff in case DB restarts or connection is dropped
* Works in node and in the browser
* Provides upserts and "get and update" functions
* Support for optionally ignoring conflicts, missing docs, etc...
* Designed for both CouchDB 1 and CouchDB 2

## Table of Contents

* [[Getting Started|Getting Started]]
* Don't just relax. Slouch!
* Reference
  * attachment
    * get(dbName, docId, attachmentName)
    * destroy(dbName, docId, attachmentName, rev)
  * config
    * get(path)
    * set(path)
    * setCompactionRule(dbName, rule)
    * setCouchDBMaxDBsOpen(maxDBsOpen)
    * setCouchHttpdAuthTimeout(timeoutSecs)
    * setCouchHttpdAuthAllowPersistentCookies(allow)
    * setLogLevel(level)
    * setHttpdMaxConnections(maxConnections)
    * unset(path)
    * unsetIgnoreMissing(path)
  * db
    * all(dbName)
    * changes(dbName)
    * copy(fromDBName, toDBName)
    * create(dbName)
    * destroy(dbName)
    * exists(dbName)
    * replicate(params)
    * get(dbName)
    * view(dbName)
    * viewArray(dbName)
  * doc
    * ignoreConflict(promiseFactory)
    * isMissingError(err)
    * ignoreMissing(promiseFactory)
    * create(dbName, doc)
    * createAndIgnoreConflict(dbName, doc)
    * update(dbName, doc)
    * updateIgnoreConflict(dbName, doc)
    * get(dbName, docId)
    * getIgnoreMissing(dbName, id)
    * exists(dbName, id)
    * createOrUpdate(dbName, doc)
    * createOrUpdateIgnoreConflict(dbName, doc)
    * upsert(dbName, doc)
    * getMergeUpdate(dbName, doc)
    * getMergeCreateOrUpdate(dbName, doc)
    * getMergeUpdateIgnoreConflict(dbName, doc)
    * getMergeUpsert(dbName, doc)
    * getModifyUpsert(dbName, docId, onGetPromiseFactory)
    * allArray(dbName, params)
    * all(dbName, params)
    * destroyAllNonDesign(dbName)
    * destroyAll(dbName, keepDesignDocs)
    * destroy(dbName, docId, docRev)
    * destroyIgnoreConflict(dbName, docId, docRev)
    * getAndDestroy(dbName, docId)
    * markAsDestroyed(dbName, docId)
    * setDestroyed(doc)
  * ExcludeDesignDocIterator
  * membership
    * 
    * 
    * 
    * 
    * 
    * 
    * 
    * 
    * 
    * 
    * 
    * 
    * 
  * NotAuthenticatedError
  * security
    * 
    * 
    * 
    * 
    * 
    * 
    * 
    * 
    * 
    * 
    * 
    * 
    * 
  * system
    * 
    * 
    * 
    * 
    * 
    * 
    * 
    * 
    * 
    * 
    * 
    * 
    * 
  * user
    * 
    * 
    * 
    * 
    * 
    * 
    * 
    * 
    * 
    * 
    * 
    * 
    * 

