# Numbers  
## IsEven
_Full Namespace_:  
`MasterExtensionKit.Core.Numbers.Validations`

**Description**:  
Evaluates if number is Even

**Signature(s)**:  
`source.IsEven()`  

**Parameters**:

|Name |Type |Description |Default |
|-----|------|------|------|
|source |`int` |The Source int |N/A |
  
**Returns**:  
`bool`  
True or False if passes evaluation
  
**Possible Exceptions**:  
`SourceNullException`  

**Example**:  
~~~C#
int firstNumber = 1;
int secondNumber = 2;
int thirdNumber = 0;

var result1 = firstNumber.IsEven();
var result2 = secondNumber.IsEven();
var result3 = thirdNumber.IsEven();

--- RESULT ---
result1 => False
result2 => True
result3 => False
~~~
## IsGreaterThan
_Full Namespace_:  
`MasterExtensionKit.Core.Numbers.Validations`

**Description**:  
Evaluates if given number is greater than provided number

**Signature(s)**:  
`source.IsGreaterThan(N minimumValue)`  

**Parameters**:

|Name |Type |Description |Default |
|-----|------|------|------|
|source |N => `int` or `decimal` or `float` |The Source N|N/A |
|minimumValue |N => `int` or `decimal` or `float` |The number to evaluate against |N/A |
  
**Returns**:  
`bool`  
True or False if passes evaluation
  
**Possible Exceptions**:  
`SourceNullException`  

**Example**:  
~~~C#
int firstNumber = 1;
int secondNumber = 2;

var result1 = firstNumber.IsGreaterThan(secondNumber);
var result2 = secondNumber.IsGreaterThan(firstNumber);
var result3 = firstNumber.IsGreaterThan(firstNumber);

--- RESULT ---
result1 => False
result2 => True
result3 => False
~~~
## IsGreaterThanOrEqual
_Full Namespace_:  
`MasterExtensionKit.Core.Numbers.Validations`

**Description**:  
Evaluates if given number is greater than or equal to provided number

**Signature(s)**:  
`source.IsGreaterThanOrEqual(N minimumValue)`  

**Parameters**:

|Name |Type |Description |Default |
|-----|------|------|------|
|source |N => `int` or `decimal` or `float` |The Source N|N/A |
|minimumValue |N => `int` or `decimal` or `float` |The number to evaluate against |N/A |
  
**Returns**:  
`bool`  
True or False if passes evaluation
  
**Possible Exceptions**:  
`SourceNullException`  

**Example**:  
~~~C#
int firstNumber = 1;
int secondNumber = 2;

var result1 = firstNumber.IsGreaterThanOrEqual(secondNumber);
var result2 = secondNumber.IsGreaterThanOrEqual(firstNumber);
var result3 = firstNumber.IsGreaterThanOrEqual(firstNumber);

--- RESULT ---
result1 => False
result2 => True
result3 => True
~~~
## IsLessThan
_Full Namespace_:  
`MasterExtensionKit.Core.Numbers.Validations`

**Description**:  
Evaluates if given number is less than provided number

**Signature(s)**:  
`source.IsLessThan(N maximumValue)` 

**Parameters**:

|Name |Type |Description |Default |
|-----|------|------|------|
|source |N => `int` or `decimal` or `float` |The Source N|N/A |
|maximumValue |N => `int` or `decimal` or `float` |The number to evaluate against |N/A |
  
**Returns**:  
`bool`  
True or False if passes evaluation
  
**Possible Exceptions**:  
`SourceNullException`  

**Example**:  
~~~C#
int firstNumber = 1;
int secondNumber = 2;

var result1 = firstNumber.IsLessThan(secondNumber);
var result2 = secondNumber.IsLessThan(firstNumber);
var result3 = firstNumber.IsLessThan(firstNumber);

--- RESULT ---
result1 => True
result2 => False
result3 => False
~~~
## IsLessThanOrEqual
_Full Namespace_:  
`MasterExtensionKit.Core.Numbers.Validations`

**Description**:  
Evaluates if given number is less than or equal to provided number

**Signature(s)**:  
`source.IsLessThanOrEqual(N maximumValue)` 

**Parameters**:

|Name |Type |Description |Default |
|-----|------|------|------|
|source |N => `int` or `decimal` or `float` |The Source N|N/A |
|maximumValue |N => `int` or `decimal` or `float` |The number to evaluate against | |
  
**Returns**:  
`bool`  
True or False if passes evaluation
  
**Possible Exceptions**:  
`SourceNullException`  

**Example**:  
~~~C#
int firstNumber = 1;
int secondNumber = 2;

var result1 = firstNumber.IsLessThanOrEqual(secondNumber);
var result2 = secondNumber.IsLessThanOrEqual(firstNumber);
var result3 = firstNumber.IsLessThanOrEqual(firstNumber);

--- RESULT ---
result1 => True
result2 => False
result3 => True
~~~
## IsOdd
_Full Namespace_:  
`MasterExtensionKit.Core.Numbers.Validations`

**Description**:  
Evaluates if number is Odd

**Signature(s)**:  
`source.IsOdd()`  

**Parameters**:

|Name |Type |Description |Default |
|-----|------|------|------|
|source |`int` |The Source int |N/A |
  
**Returns**:  
`bool`  
True or False if passes evaluation
  
**Possible Exceptions**:  
`SourceNullException`  

**Example**:  
~~~C#
int firstNumber = 1;
int secondNumber = 2;
int thirdNumber = 0;

var result1 = firstNumber.IsOdd();
var result2 = secondNumber.IsOdd();
var result3 = thirdNumber.IsOdd();

--- RESULT ---
result1 => True
result2 => False
result3 => False
~~~