### IsNumeric
_Full Namespace_: MasterExtensionKit.String.Checks  
_Signature_: String.IsNumeric()  
_Parameters_: None  
_Returns_: Boolean  
_Details_: Returns true if the value is numeric (int, decimal, double, float)  
_Possible Exceptions_: None  

### IsValidEmail
_Full Namespace_: MasterExtensionKit.String.Checks  
_Signature_: String.IsValidEmail(string format)  
_Parameters_: format is optional as it has a default value of "_^[\w-\.]+@([\w-]+\.)+[\w-]{2,4}$_".  You can replace this with your own Regular Expression value.  
_Returns_: Boolean  
_Details_: Returns true if the given string matches the provided or default regular expression  
_Possible Exceptions_: None  

### Encrypt
_Full Namespace_: MasterExtensionKit.String.Functions  
_Signature_: String.Encrypt(string key)  
_Parameters_: key is the encryption 'password'  
_Returns_: String  
_Details_: Will return the given string with RSA Encryption using the provided key  
_Possible Exceptions_:  ArgumentException  

### Decrypt
_Full Namespace_: MasterExtensionKit.String.Functions  
_Signature_: String.Decrypt(string key)  
_Parameters_: key is the encryption 'password'  
_Returns_: String  
_Details_: Will return the given string (encryped dat) unencrypted using the provided key  
_Possible Exceptions_:  ArgumentException  

### ToInteger
_Full Namespace_: MasterExtensionKit.String.Functions  
_Signature_: String.ToInteger(bool ignoreError)  
_Parameters_: ignoreError is optional and has a default value of true.  If switched to false, an exception will be thrown if the extension is unable to convert the string value to an integer.  
_Returns_: Nullable Integer  
_Details_: Converts the given string value to an integer.  If unable to convert, by default will return a null, else if ignoreError is true it will throw an exception.  
_Possible Exceptions_:  ConversionFailureException  

### ToPascolCase
_Full Namespace_: MasterExtensionKit.String.Functions  
_Signature_: String.ToPascolCase()  
_Parameters_: None  
_Returns_: String  
_Details_: Converts the given string to Pascol Case Style  
_Possible Exceptions_:  None  

### ToCamelCase
_Full Namespace_: MasterExtensionKit.String.Functions  
_Signature_: String.ToCamelCase()  
_Parameters_: None  
_Returns_: String  
_Details_: Converts the given string to Camel Case Style  
_Possible Exceptions_:  None  

### ToProperCase
_Full Namespace_: MasterExtensionKit.String.Functions  
_Signature_: String.ToProperCase()  
_Parameters_: None  
_Returns_: String  
_Details_: Converts the given string to Proper Case Style  
_Possible Exceptions_:  None  

### IsValidPostalCode
_Full Namespace_: MasterExtensionKit.String.Checks  
_Signature_: String.IsValidPostalCode(Country countryToValidate)  
_Parameters_: Country is an enumeration in the same namespace of available countries that can be validated.  
_Returns_: Boolean  
_Details_: Returns true if the given string matches the postal code for the provided country  
_Possible Exceptions_:  None  
**The _Country_ enumeration currently supports:**  
* United States
* United Kingdom

### ComputeHash
_Full Namespace_: MasterExtensionKit.String.Functions  
_Signature_: String.ComputeHash(HashType hashType)  
_Parameters_: HashType is an enumeration in the same namespace of available hashtypes that can used.  
_Returns_: String  
_Details_: Returns the Hash string for the given string using the provided Hash Type  
_Possible Exceptions_:  None  
**The _HashType_ enumeration currently supports:**  
* MD5
* RIPEMD160
* SHA1
* SHA256
* SHA384
* SHA512