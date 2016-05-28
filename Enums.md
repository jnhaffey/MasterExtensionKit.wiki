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
public enum DescriptiveEnum
{
    NO_DESCRIPTION = 0,
    [EnumDescription("")]
    EMPTY_DESCRIPTION = 1,
    [EnumDescription("This is a description")]
    HAS_DESCRIPTION = 2
}

var result1 = DescriptiveEnum.NO_DESCRIPTION.GetDescription();
var result2 = DescriptiveEnum.EMPTY_DESCRIPTION.GetDescription();
var result3 = DescriptiveEnum.HAS_DESCRIPTION.GetDescription();

--- RESULT ---
result1 => NULL
result2 => String.Empty
result3 => "This is a description"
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
public enum GuidEnum
{
    NO_GUID = 0,
    [EnumGuid("")]
    EMPTY_GUID = 1,
    [EnumGuid("b04219cb-f24b-4f31-8a49-63362b4e8d4b")]
    HAS_GUID = 2
}

var result1 = GuidEnum.NO_GUID.GetGuid();
var result2 = GuidEnum.EMPTY_GUID.GetGuid();
var result3 = GuidEnum.HAS_GUID.GetGuid();

--- RESULT ---
result1 => NULL
result2 => String.Empty
result3 => Guid("b04219cb-f24b-4f31-8a49-63362b4e8d4b")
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
public enum GuidEnum
{
    NO_GUID = 0,
    [EnumGuid("")]
    EMPTY_GUID = 1,
    [EnumGuid("b04219cb-f24b-4f31-8a49-63362b4e8d4b")]
    HAS_GUID = 2
}
var enumToUse = GuidEnum.NO_GUID;
var guidToUse = Guid.Parse("b04219cb-f24b-4f31-8a49-63362b4e8d4b")

var result = enumToUse.GetEnumValue(guidToUse);

--- RESULT ---
result => GuidEnum.HAS_GUID
~~~