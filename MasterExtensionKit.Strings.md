**Current Version: 1.0.2**  
# Attributes
_Full Namespace_: MasterExtensionKit.String.Attributes  
**NONE**

# Converters
_Full Namespace_: MasterExtensionKit.String.Converters  
#### ToInteger
_Signature_: `String.ToInteger(bool ignoreError)`  
_Parameters_: ignoreError is optional and has a default value of true.  If switched to false, an exception will be thrown if the extension is unable to convert the string value to an integer.  
_Returns_: `Nullable Integer`  
_Details_: Converts the given string value to an integer.  If unable to convert, by default will return a null, else if ignoreError is true it will throw an exception.  
_Possible Exceptions_:  ConversionFailureException  
_Released In Version_: 1.0.2  

#### ToPascolCase
_Signature_: `String.ToPascolCase()`  
_Parameters_: None  
_Returns_: `String`  
_Details_: Converts the given string to Pascol Case Style  
_Possible Exceptions_:  None  
_Released In Version_: 1.0.2  

#### ToCamelCase
_Signature_: `String.ToCamelCase()`  
_Parameters_: None  
_Returns_: `String`  
_Details_: Converts the given string to Camel Case Style  
_Possible Exceptions_:  None  
_Released In Version_: 1.0.2  

#### ToProperCase
_Signature_: `String.ToProperCase()`  
_Parameters_: None  
_Returns_: `String`  
_Details_: Converts the given string to Proper Case Style  
_Possible Exceptions_:  None  
_Released In Version_: 1.0.2  

#### ToDateTime
_Signature_: `String.ToDateTime()`  
_Parameters_: None  
_Returns_: `DateTime`  
_Details_: Converts the given string to a Nullable DateTime Object  
_Possible Exceptions_:  None  
_Released In Version_: 1.1.0  

# Functions
_Full Namespace_: MasterExtensionKit.String.Functions  
#### Encrypt
_Signature_: `String.Encrypt(string key)`  
_Parameters_: key is the encryption 'password'  
_Returns_: `String`  
_Details_: Will return the given string with RSA Encryption using the provided key  
_Possible Exceptions_:  ArgumentException  
_Released In Version_: 1.0.2  

#### Decrypt
_Signature_: `String.Decrypt(string key)`  
_Parameters_: key is the encryption 'password'  
_Returns_: `String`  
_Details_: Will return the given string (encryped dat) unencrypted using the provided key  
_Possible Exceptions_:  ArgumentException  
_Released In Version_: 1.0.2  

#### ComputeHash
_Signature_: `String.ComputeHash(HashType hashType)`  
_Parameters_: Uses the HashType enumeration to set the Hash Type.  
_Returns_: `String`  
_Details_: Returns the Hash string for the given string using the provided Hash Type  
_Possible Exceptions_:  None  
_Released In Version_: 1.0.2  

# Validations
_Full Namespace_: MasterExtensionKit.String.Validations  
#### IsNumeric
_Signature_: `String.IsNumeric()`  
_Parameters_: None  
_Returns_: Boolean  
_Details_: Returns true if the value is numeric (int, decimal, double, float)  
_Possible Exceptions_: None  
_Released In Version_: 1.0.2  

#### IsValidEmail
_Signature_: `String.IsValidEmail(string format)`  
_Parameters_: format is optional as it has a default value of "_^[\w-\.]+@([\w-]+\.)+[\w-]{2,4}$_".  You can replace this with your own Regular Expression value.  
_Returns_: `Boolean`  
_Details_: Returns true if the given string matches the provided or default regular expression  
_Possible Exceptions_: None  
_Released In Version_: 1.0.2  

#### IsValidPostalCode
_Signature_: `String.IsValidPostalCode(Country countryToValidate)`  
_Parameters_: Uses the Country enumeration to set the country to validate against.  
_Returns_: `Boolean`  
_Details_: Returns true if the given string matches the postal code for the provided country  
_Possible Exceptions_:  None  
_Released In Version_: 1.0.2  

#### HasValue
_Signature_: `String.HasValue()`  
_Parameters_: None  
_Returns_: `Boolean`  
_Details_: Returns true if the given string has any value  
_Possible Exceptions_:  None  
_Released In Version_: 1.1.0  

#### IsGuid
_Signature_: `String.IsGuid()`  
_Parameters_: None  
_Returns_: `Boolean`  
_Details_: Returns true if the given string is a valid Guid  
_Possible Exceptions_:  None  
_Released In Version_: 1.1.0  

#### IsValidIpAddress
_Signature_: `String.IsValidIpAddress()`  
_Parameters_: None  
_Returns_: `Boolean`  
_Details_: Returns true if the given string is a valid IP Address  
_Possible Exceptions_:  None  
_Released In Version_: 1.1.0  

# Enumerations
_Full Namespace_: MasterExtensionKit.String.Enumerations  

* Country
 	* United States
 	* United Kingdom

* HashType
    *  MD5
    * RIPEMD160
    * SHA1
    * SHA256
    * SHA384
    * SHA512