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
~~~

--- RESULT ---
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
~~~

--- RESULT ---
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
~~~C#

--- RESULT ---
~~~