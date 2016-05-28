# DateTimes  
## Age
_Full Namespace_:  
`MasterExtensionKit.Core.Datetimes.Functions`

**Description**:  
Get an age from a given datetime

**Signature(s)**:  
`source.Age()`  

**Parameters**:

|Name |Type |Description |Default |
|-----|------|------|------|
|source |`DateTime` |The Source DateTime |N/A |
  
**Returns**:  
`int`  
The age, in years, from the given datetime value
  
**Possible Exceptions**:  
`SourceNullException`  

**Example**:  
_Assume today's date is 1/1/2015_
~~~
DateTime birthday1 = new DateTime(2000, 1, 2);
DateTime birthday2 = new DateTime(2000, 1, 1);
DateTime birthday3 = new DateTime(2000, 12, 31);

var result1 = birthday1.Age();
var result2 = birthday2.Age();
var result3 = birthday3.Age();

--- RESULT ---
result1 => 15
result2 => 15
result3 => 14
~~~
## StartOfWeek
_Full Namespace_:  
`MasterExtensionKit.Core.Datetimes.Functions`

**Description**:  
Get the start of the week for the given date

**Signature(s)**:  
`source.StartOfWeek(DateOfWeek startOfWeek)`  

**Parameters**:

|Name |Type |Description |Default |
|-----|------|------|------|
|source |`DateTime` |The Source DateTime |N/A |
|startOfWeek |`DateOfWeek` |Optional: DayOfWeek to start the week |DateOfWeek.Monday |
  
**Returns**:  
`DateTime`  
DateTime for the start of the week for the given source datetime
  
**Possible Exceptions**:  
`SourceNullException`  

**Example**:  
_Assume today's date is 1/1/2015_  
_Assume today's date is a Wednesday_
~~~
DateTime today = new DateTime(2015,1,1);
var result1 = today.StartOfWeek(DateOfWeek.Monday);
var result2 = today.StartOfWeek(DateOfWeek.Sunday);

--- RESULT ---
result1 => 2014-12-30
result1 => 2014-12-29
~~~
## IsWeekend
_Full Namespace_:  
`MasterExtensionKit.Core.Datetimes.Validations`

**Description**:  
Evaluates if provided date is a Saturday or Sunday

**Signature(s)**:  
`source.IsWeekend()`  

**Parameters**:

|Name |Type |Description |Default |
|-----|------|------|------|
|source |`DateTime` |The Source DateTime|N/A |

  
**Returns**:  
`bool`  
True or False if passes evaluation
  
**Possible Exceptions**:  
`SourceNullException`  

**Example**:    
_Assume the date 1/1/2015 is a Monday_
~~~C#
DateTime date1 = new DateTime(2015,1,1);
DateTime date2 = new DateTime(2014,2,31);
var result1 = date1.IsWeekend();
var result2 = date2.IsWeekend();

--- RESULT ---
result1 => False
result2 => True
~~~