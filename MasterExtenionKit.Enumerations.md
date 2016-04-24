**Current Version: 1.0.2**  
# Attributes
_Full Namespace_: MasterExtensionKit.Enumerations.Attributes  
#### EnumDescription
_Signature_: `[EnumDescription(String value)]`  
_Parameters_: Value is the string description  
_Returns_: N/A  
_Details_: Will set the String Value for a given Enumeration.  
_Possible Exceptions_: None  
_Released In Version_: 1.0.2  

#### EnumGuid
_Signature_: `[EnumGuid(String value)]`  
`[EnumGuid(Guid value)]`  
_Parameters_: Value is the Guid Id  
_Returns_: N/A  
_Details_: Will set the Guid Value for a given Enumeration.  
_Possible Exceptions_: None  
_Released In Version_: 1.1.0  
**NOTE:** If a blank string is used, an Guid.Empty is set  

# Converters
_Full Namespace_: MasterExtensionKit.Enumerations.Converters  
**NONE**  

# Functions
_Full Namespace_: MasterExtensionKit.Enumerations.Functions  
#### GetDescription
_Signature_: `Enumeration.GetDescription()`  
_Parameters_: None  
_Returns_: `String`  
_Details_: Will Return the String Value for a given Enumeration, if one has been applied.  
_Possible Exceptions_: None  
_Released In Version_: 1.0.2  
**_Requires the use of the EnumDescription Attribute._**  

#### GetGuid
_Signature_: `Enumeration.GetGuid()`  
_Parameters_: None  
_Returns_: `Guid`  
_Details_: Will Return the Guid Value for a given Enumeration, if one has been applied.  
_Possible Exceptions_: None  
_Released In Version_: 1.1.0  
**_Requires the use of the EnumGuid Attribute._**  

#### GetEnumValue
_Signature_: `Enumeration.GetEnumValue(Guid value)`  
_Parameters_: Value is the Guid that will be looked for  
_Returns_: `Enumeration`  
_Details_: Will Return the Enumeration Value for a given Enumeration, if one is found with the provided Guid Value applied.  
_Possible Exceptions_: None  
_Released In Version_: 1.1.0  
**_Requires the use of the EnumGuid Attribute._**  
**NOTE:** You must use an instance of the Enumeration for the method to be visible.

# Validations
_Full Namespace_: MasterExtensionKit.Enumerations.Validations  
**NONE**