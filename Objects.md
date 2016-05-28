# Objects  
## IsNull
_Full Namespace_:  
`MasterExtensionKit.Core.Objects.Validations`

**Description**:  
Evaluates if an object is null  
NOTE: _When source is `T`, it must be of type struct._

**Signature(s)**:  
`source.IsNull()`  

**Parameters**:

|Name |Type |Description |Default |
|-----|------|------|------|
|source |N => `object` or `T` |The Source N|N/A |
  
**Returns**:  
`bool`  
True or False if passes evaluation
  
**Possible Exceptions**:  
None

**Example**:  
~~~C#
Object object1;
AClass myClass = new AClass();

var result1 = object1.IsNull();
var result2 = myClass.IsNull():

--- RESULT ---
result1 => True
result2 => False
~~~