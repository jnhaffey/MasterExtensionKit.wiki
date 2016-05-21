# Enums  
## GetDescription
_Full Namespace_:  
`MasterExtensionKit.Core.Enums.Functions`

**Description**:  
Returns the String Value for a given enumeration, if one exists.  
NOTE: _Requires the [EnumDescription Attribute](https://github.com/jnhaffey/MasterExtensionKit/wiki/Attributes)_

**Signature(s)**:  
`source.GetDescription()`  

**Parameters**:

|Name |Type |Description |Default |
|-----|------|------|------|
|source |`Enum` |The Source Enum|N/A |
  
**Returns**:  
`String`  
The stored description for the Enum Value, if one exists
  
**Possible Exceptions**:  
`SourceNullException`  

**Example**:  
~~~C#

--- RESULT ---
~~~
## GetGuid
_Full Namespace_:  
`MasterExtensionKit.Core.Enums.Functions`

**Description**:  
Returns the Guid Value for a given enumeration, if one exists.
NOTE: _Requires the [EnumGuid Attribute](https://github.com/jnhaffey/MasterExtensionKit/wiki/Attributes)_

**Signature(s)**:  
`source.GetGuid()`  

**Parameters**:

|Name |Type |Description |Default |
|-----|------|------|------|
|source |`Enum` |The Source Enum|N/A |
  
**Returns**:  
`Guid`  
The stored guid for the Enum Value, if one exists
  
**Possible Exceptions**:  
`SourceNullException`  

**Example**:  
~~~C#

--- RESULT ---
~~~
## GetEnumValue
_Full Namespace_:  
`MasterExtensionKit.Core.Enums.Functions`

**Description**:  
Returns the Enum Value with the associated Guid, if one exists.  
NOTE: _Requires the [EnumGuid Attribute](https://github.com/jnhaffey/MasterExtensionKit/wiki/Attributes)._  
NOTE: The Enum Source must already have a given value before you can call the extension._

**Signature(s)**:  
`source.GetEnumValue<T>(Guid guid, bool ignoreError)`  

**Parameters**:

|Name |Type |Description |Default |
|-----|------|------|------|
|source |`T` |The Source T |N/A |
|guid |`Guid` |The guid you are looking for |N/A |
|ignoreError |`bool` |Optional: Flag to ignore exceptions |true |
  
**Returns**:  
`T`  
The enum's value
  
**Possible Exceptions**:  
`SourceNullException`  
`ArgumentNullException`  
NOTE: _If ignoreError = True and an Exception occures, the default value for the enum will be returns._

**Example**:  
~~~C#

--- RESULT ---
~~~