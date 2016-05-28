# Collections  
## Compare
_Full Namespace_:  
`MasterExtensionKit.Core.Collection.Functions`

**Description**:  
Compares two collections of the same type

**Signature(s)**:  
`source.Compare<TSource>(IEnumerable<TSource> secondaryCollection)`  

**Parameters**:

|Name |Type |Description |Default |
|-----|------|------|------|
|source |`IEnumerable<TSource>` |The Source Collection|N/A |
|secondaryCollection |`IEnumerable<TSource>` |The Secondary Collection|N/A |
  
**Returns**:  
`CollectionCompareResults<TSource>`  
Provides list of what is missing in each collection, respectively
  
**Possible Exceptions**:  
`SourceNullException`  
`SourceEmptyException`

**Example**:  
~~~C#
List<int> Collection1 = new List<int> {1, 2, 3, 4, 5, 6, 7};
List<int> Collection2 = new List<int> {4, 5, 6, 7, 8, 9, 10};
CollectionCompareResults<int> result = Collection1.Compare(Collection2);

--- RESULT ---
result.missingSourceRecords => {1, 2, 3}
result.missingSecondaryRecords => {8, 9, 10}
~~~
___
## DistinctBy
_Full Namespace_:  
`MasterExtensionKit.Core.Collection.Functions`

**Description**:  
Gets a distinct collection based on the key selector

**Signature(s)**:  
`source.DistinctBy<TSource, TKey>(Func<TSource, TKey> keySelector)`  

**Parameters**:

|Name |Type | Description |Default |
|-----|------|------|------|
|source |`IEnumerable<TSource>` |The Source Collection|N/A |
|keySelector |`Func<TSource, TKey>` |The Selection Key |N/A |
  
**Returns**:  
`IEnumerable<TSource>`  
The modified collection of Distinct Values
  
**Possible Exceptions**:  
None

**Example**:  
~~~C#
List<int> Collection2 = new List<int> {1, 2, 3, 4, 5, 6, 7, 4, 5, 6, 7, 8, 9, 10};
var result = collection.DistinctBy(m => m).ToList();

--- RESULT --
result => {1, 2, 3, 4, 5, 6, 7, 8, 9, 10}
~~~
___
## FilterExact
_Full Namespace_:  
`MasterExtensionKit.Core.Collection.Functions`

**Description**:  
Tightly Filters the collection based on the given property and value

**Signature(s)**:  
`source.FilterExact<T>(string propertyName, string value)`  

**Parameters**:

|Name |Type | Description |Default |
|-----|------|------|------|
|source | `IEnumerable<T>` |The Collection Source |N/A |
|propertyName |`String` |The property name |N/A |
|value |`String` |The value of the property |N/A |
  
**Returns**:  
`IEnumerable<T>`  
The filtered collection
  
**Possible Exceptions**:  
`SourceNullException`  
`PropertyNotFoundException`

**Example**:  
~~~C#
public class Customer
{
    public int Id {get; set;}
    public string firstName {get; set;}
    public string lastName {get; set;}
}

List<Customer> collection = new List<Customer>
{
    new Customer {Id = 1, firstName = "John", lastName = "Smith"},
    new Customer {Id = 2, firstName = "Jan", lastName = "Smith"},
    new Customer {Id = 3, firstName = "John", lastName = "Doe"},
    new Customer {Id = 4, firstName = "Fred", lastName = "Smith"},
}

var firstResults = collection.FilterExact("firstName","John");
var secondResults = collection.FilterExact("lastName","Smith");
var thirdResults = collection.FilterExact("firstName","Jo");

--- RESULT ---
firstResults => [{Id = 1, firstName = "John", lastName = "Smith"},{Id = 3, firstName = "John", lastName = "Doe"}]
secondResults => [{Id = 1, firstName = "John", lastName = "Smith"},{Id = 2, firstName = "Jan", lastName = "Smith"},{Id = 4, firstName = "Fred", lastName = "Smith"}]
thirdResults => []
~~~
___
## Filter (v1)
_Full Namespace_:  
`MasterExtensionKit.Core.Collection.Functions`

**Description**:  
Loosely Filters the collection based on the given property and value

**Signature(s)**:  
`source.Filter<T>(string propertyName, string value)`  

**Parameters**:

|Name |Type | Description |Default |
|-----|------|------|------|
|source |`IEnumerable<T>` |The Collection Source |N/A |
|propertyName |`String` |The property name |N/A |
|value |`String` |The value of the property |N/A |
  
**Returns**:  
`IEnumerable<T>`  
The filtered collection
  
**Possible Exceptions**:  
`SourceNullException`  
`PropertyNotFoundException`

**Example**:  
~~~C#
public class Customer
{
    public int Id {get; set;}
    public string firstName {get; set;}
    public string lastName {get; set;}
}

List<Customer> collection = new List<Customer>
{
    new Customer {Id = 1, firstName = "John", lastName = "Smith"},
    new Customer {Id = 2, firstName = "Jan", lastName = "Smith"},
    new Customer {Id = 3, firstName = "John", lastName = "Doe"},
    new Customer {Id = 4, firstName = "Fred", lastName = "Smith"},
}

var results = collection.Filter("firstName","Jo");

--- RESULT ---
results => [{Id = 1, firstName = "John", lastName = "Smith"},{Id = 3, firstName = "John", lastName = "Doe"}]
~~~
___
## Filter (v2)
_Full Namespace_:  
`MasterExtensionKit.Core.Collection.Functions`

**Description**:  
Loosely Filters the collection based on the given property and value

**Signature(s)**:  
`source.Filter<T>(PropertyInfo propertyInfo, string value)`  

**Parameters**:

|Name |Type | Description |Default |
|-----|------|------|------|
|source |`IEnumerable<T>` |The Collection Source |N/A |
|propertyInfo |`PropertyInfo` |The property info |N/A |
|value |`String` |The value of the property |N/A |
  
**Returns**:  
`IEnumerable<T>`  
The filtered collection
  
**Possible Exceptions**:  
`SourceNullException`  

**Example**:  
~~~C#
public class Customer
{
    public int Id {get; set;}
    public string firstName {get; set;}
    public string lastName {get; set;}
}

List<Customer> collection = new List<Customer>
{
    new Customer {Id = 1, firstName = "John", lastName = "Smith"},
    new Customer {Id = 2, firstName = "Jan", lastName = "Smith"},
    new Customer {Id = 3, firstName = "John", lastName = "Doe"},
    new Customer {Id = 4, firstName = "Fred", lastName = "Smith"},
}

var propInfo = collection.First().GetType().GetProperty("firstName", BindingFlags.IgnoreCase | BindingFlags.Public | BindingFlags.Instance);

var results = collection.Filter(propInfo,"Jo");

--- RESULT ---
results => [{Id = 1, firstName = "John", lastName = "Smith"},{Id = 3, firstName = "John", lastName = "Doe"}]
~~~
___
## OrderByAscending
_Full Namespace_:  
`MasterExtensionKit.Core.Collection.Functions`

**Description**:  
Orders the collection by the provided Property in Ascending Order

**Signature(s)**:  
`source.OrderByAscending<TSource>(string propertyName)`  

**Parameters**:

|Name |Type | Description |Default |
|-----|------|------|------|
|source |`IEnumerable<T>` |The Collection Source |N/A |
|propertyName |`String` |The property name |N/A |
  
**Returns**:  
`IEnumerable<T>`  
The ordered collection
  
**Possible Exceptions**:  
`SourceNullException`  
`ArgumentNullException`  
`PropertyNotFoundException`

**Example**:  
~~~C#
public class Account
{
    public int Id {get; set;}
    public decimal Balance {get; set;}
}

List<Account> collection = new List<Account>
{
    new Account {Id = 1, Balance = 1258.15},
    new Account {Id = 2, Balance = 435.35},
    new Account {Id = 3, Balance = 90.79},
    new Account {Id = 4, Balance = 859.00},
}

var results = collection.OrderByAscending("Balance");

--- RESULT ---
results => [{Id = 3, Balance = 90.79},{Id = 2, Balance = 435.35},{Id = 4, Balance = 859.00},{Id = 1, Balance = 1258.15}]
~~~
___
## OrderByDescending
_Full Namespace_:  
`MasterExtensionKit.Core.Collection.Functions`

**Description**:  
Orders the collection by the given property in Descending Order

**Signature(s)**:  
`source.OrderByDescending<TSource>(string propertyName)`  

**Parameters**:

|Name |Type | Description |Default |
|-----|------|------|------|
|source |`IEnumerable<T>` |The Collection Source |N/A |
|propertyName |`String` |The property name |N/A |
  
**Returns**:  
`IEnumerable<T>`  
The ordered collection
  
**Possible Exceptions**:  
`SourceNullException`  
`ArgumentNullException`  
`PropertyNotFoundException`

**Example**:  
~~~C#
public class Account
{
    public int Id {get; set;}
    public decimal Balance {get; set;}
}

List<Account> collection = new List<Account>
{
    new Account {Id = 1, Balance = 1258.15},
    new Account {Id = 2, Balance = 435.35},
    new Account {Id = 3, Balance = 90.79},
    new Account {Id = 4, Balance = 859.00},
}

var results = collection.OrderByDescending("Balance");

--- RESULT ---
results => [{Id = 1, Balance = 1258.15},{Id = 4, Balance = 859.00},{Id = 2, Balance = 435.35},{Id = 3, Balance = 90.79}]
~~~
___
## Page
_Full Namespace_:  
`MasterExtensionKit.Core.Collection.Functions`

**Description**:  
 Reduces the collection to a given page length and given page

**Signature(s)**:  
`source.Page<T>(int pageSize, int pageNumber)`  

**Parameters**:

|Name |Type | Description |Default |
|-----|------|------|------|
|source |`IEnumerable<T>` |The Collection Source |N/A |
|pageSize |`int` |The size of each page |10 |
|pageNumber |`int` |The page wanting to be returned |1 |
  
**Returns**:  
`IEnumerable<T>`  
The requested page of the paged collection
  
**Possible Exceptions**:  
`SourceNullException`  
`PageOutOfRangeException`  

**Example**:  
~~~C#
List<int> collection = new List<int> {10, 9, 8, 7, 6, 5, 4, 3, 2, 1};
var result = collection.Page(2,2);

--- RESULT ---
result => {8, 7}
~~~
___
## Range
_Full Namespace_:  
`MasterExtensionKit.Core.Collection.Functions`

**Description**:  
Reduces the collection to the given range

**Signature(s)**:  
`source.Range<T>(int startIndex, int endIndex)`  

**Parameters**:

|Name |Type | Description |Default |
|-----|------|------|------|
|source |`IEnumerable<T>` |The Collection Source |N/A |
|startIndex |`int` |The start of the range |N/A |
|endIndex |`int` |The end of the range |N/A |
  
**Returns**:  
`IEnumerable<T>`  
The requested range with in the collection
  
**Possible Exceptions**:  
`SourceNullException`  
`IndexOutOfRangeException`  

**Example**:  
~~~C#
List<int> collection = new List<int> {10, 9, 8, 7, 6, 5, 4, 3, 2, 1};
var result = collection.Range(5,6);

--- RESULT ---
result => {5, 4}
~~~
___
## Search
_Full Namespace_:  
`MasterExtensionKit.Core.Collection.Functions`

**Description**:  
Searches a collection for a term

**Signature(s)**:  
`source.Search<T>(string searchTerm)`  

**Parameters**:

|Name |Type | Description |Default |
|-----|------|------|------|
|source |`IEnumerable<T>` |The Collection Source |N/A |
|searchTerm |`String` |The term to search for |N/A |
  
**Returns**:  
`IEnumerable<T>`  
The filtered collection results from the search
  
**Possible Exceptions**:  
`SourceNullException`    

**Example**:  
~~~C#
public class Customer
{
    public int Id {get; set;}
    public string Name {get; set;}
    public decimal Balance {get; set;}
}

List<Customer> collection = new List<Customer>
{
    new Customer {Id = 1, Name = "John", Balance = 100},
    new Customer {Id = 2, Name = "Jan", Balance = 75},
    new Customer {Id = 3, Name = "Dan", Balance = 250},
    new Customer {Id = 4, Name = "Fred", Balance = 100},
}

var results1 = collection.Search("Dan");
var results2 = collection.Search(100);

--- RESULT ---
results1 => [{Id = 3, Name = "Dan", Balance = 250}]
results2 => [{Id = 1, Name = "John", Balance = 100},{Id = 4, Name = "Fred", Balance = 100}]
~~~
___
## Shuffle
_Full Namespace_:  
`MasterExtensionKit.Core.Collection.Functions`

**Description**:  
Shuffles the order of the collection

**Signature(s)**:  
`source.Shuffle<T>()`  

**Parameters**:

|Name |Type | Description |Default |
|-----|------|------|------|
|source |`IEnumerable<T>` |The Collection Source |N/A |
  
**Returns**:  
`IEnumerable<T>`  
The shuffled collection
  
**Possible Exceptions**:  
`SourceNullException`    

**Example**:  
~~~C#
List<int> collection = new List<int> {1, 2, 3, 4, 5};
var results1 = collection.Shuffle();
var results2 = collection.Shuffle();

--- RESULT ---
results1 => Will not equal collection nor will they equal results2
results1 => Will not equal collection nor will they equal results1
~~~
___
## WhereIf
_Full Namespace_:  
`MasterExtensionKit.Core.Collection.Functions`

**Description**:  
 Executes the predicate, only if the condition is true

**Signature(s)**:  
`source.WhereIf<TSource>(bool condition, Func<TSource, bool> predicate)`  

**Parameters**:

|Name |Type | Description |Default |
|-----|------|------|------|
|source |`<TSource>` => IQuerable OR IEnumerable |The Collection Source |N/A |
|condition |`bool` |The condition flag to execute the predicate |N/A |
|predicate |`Func<TSource, bool>` |The predicate to be executed |N/A |
  
**Returns**:  
`<TSource>`  
The collection filtered on the where clause, if executed
  
**Possible Exceptions**:  
`SourceNullException`    

**Example**:  
~~~C#
public class Customer
{
    public int Id {get; set;}
    public string Name {get; set;}
    public decimal Balance {get; set;}
}

List<Customer> collection = new List<Customer>
{
    new Customer {Id = 1, Name = "John", Balance = 100},
    new Customer {Id = 2, Name = "Jan", Balance = 75},
    new Customer {Id = 3, Name = "Dan", Balance = 250},
    new Customer {Id = 4, Name = "Fred", Balance = 100},
}

bool OnlyAccountsLessThan100 = true;
bool OnlyAccountsMoreThan100 = false;

var results1 = collection.WhereIf(OnlyAccountsLessThan100, c => c.Balance < 100);
var results2 = collection.WhereIf(OnlyAccountsMoreThan100, c => c.Balance > 100);

--- RESULT ---
results1 => [{Id = 2, Name = "Jan", Balance = 75}]
results2 => [{Id = 1, Name = "John", Balance = 100},{Id = 2, Name = "Jan", Balance = 75},{Id = 3, Name = "Dan", Balance = 250},{Id = 4, Name = "Fred", Balance = 100},]
~~~
___