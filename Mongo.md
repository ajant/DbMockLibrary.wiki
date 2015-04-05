DbMockLibrary\Mongo
===========================
Mongo extends [AbstractImplementation](https://github.com/ajant/DbMockLibrary/wiki/AbstractImplementation) class and is therefore singleton. It provides wrapper for [Mongo](https://www.mongodb.org/) implementation of the library.
Usage examples
==============================
For additional help, look at the tests, additional input scenarios are tested.
initMongo(array $initialData, $database, array $dependencies)
------------------------------
Initializes connection to Mongo database as well as dummy data and dependency data.
```
DataContainer::setUp(['collection' => ['id1', 'id2']]);
DataContainer::setUp(['collection']);
DataContainer::setUp([]);
```