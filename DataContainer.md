DbMockLibrary\DataContainer
===========================
DataContainer extends [Base](https://github.com/ajant/DbMockLibrary/wiki/Base) class and is therefore singleton as well. It provides most basic features for handling dummy data. On its own, it is not terribly useful for the users, but its features form the backbone of the library, while providing nice code separation.
Usage examples
==============================
For additional help, look at the tests, additional input scenarios are tested.
initDataContainer
------------------------------
Initializes dummy data.
```
DataContainer::initDataContainer(['collection' => ['row1' => ['column1' => 1]]]);
```
resetData
------------------------------
Resets data to the starting state, by undoing any changes dummy data might have suffered after initialization. Should be done during tear down process of any test which manipulated dummy data, so that next test can work with clean data.
```
DataContainer::resetData();
```