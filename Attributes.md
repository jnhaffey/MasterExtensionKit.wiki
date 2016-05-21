# Attributes
**Special Section**:  
This namespace does not hold extension methods.  
You will find Attributes that are used by extension methods in this library here.

## EnumDescription Attribute
_Full Namespace_:  
`MasterExtensionKit.Core.Attributes`

**Description**:  
Holds a Description Value for a given Enumeration Value

**Signature(s)**:  
`[EnumDescription(String value)]`  

**Parameters**:  

|Name |Type |Description |
|-----|------|------|
|value |String |The String to be stored |
  
**Returns**:  
None
  
**Possible Exceptions**:  
None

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
~~~
___
## EnumGuid Attribute
_Full Namespace_:  
`MasterExtensionKit.Core.Attributes`

**Description**:  
Holds a Guid Value for a given Enumeration Value

**Signature(s)**:  
`[EnumGuidAttribute(String guid)]`  
`[EnumGuidAttribute(Guid guid)]`
  
**Parameters**:
 
|Name |Type |Description |
|-----|------|------|
|guid |String |The Guid to be stored |

**OR**

|Name |Type |Description |
|-----|------|------|
|guid |Guid |The Guid to be stored |

**Returns**:  
None

**Possible Exceptions**:  
None

**Example**:  
~~~C#
public enum GuidEnum
{
    NO_GUID = 0,

    [EnumGuid(Guid.Parse("b04219cb-f24b-4f31-8a49-63362b4e8d4b"))]
    EMPTY_GUID = 1,

    [EnumGuid("b04219cb-f24b-4f31-8a49-63362b4e8d4b")]
    HAS_GUID = 2
}
~~~