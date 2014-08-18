By default all referenced objects in the saos model are marked as lazy. Therefore, repository standard find|get methods return only object 'stubs', i.e. all objects referenced from the fetched object are not initialized. 

If you need to get fully initialized object then use special repository methods designed for it. Their names end with 'AndInitialize'. Use them carefully because there are often dozens of databases query executions needed to initialize the whole object tree.

Example:

judgmentRepository.findOne(String id) - gets uninitialized Judgment object
judgmentRepository.findOneAndInitialize(String id) - gets Judgment object with initialized sub-objects, e.g. judges and court.


In some cases you will want only some specific attributes initialized - if it is justifiable - write your own custom query.

