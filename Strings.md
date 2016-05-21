# Strings  
## FromBase64
_Full Namespace_:  
`MasterExtensionKit.Core.Converters`

**Description**:  
Converts the given string (base64) to a string

**Signature(s)**:  
`source.FromBase64()`  

**Parameters**:

|Name |Type |Description |Default |
|-----|------|------|------|
|source |`string` |The Source String|N/A |
  
**Returns**:  
`string`  
The string value
  
**Possible Exceptions**:  
`SourceNullException`  

**Example**:  
~~~C#

--- RESULT ---
~~~
## ToBase64
_Full Namespace_:  
`MasterExtensionKit.Core.Converters`

**Description**:  
Converts the given string to a Base64 string

**Signature(s)**:  
`source.ToBase64()`  

**Parameters**:

|Name |Type |Description |Default |
|-----|------|------|------|
|source |`string` |The Source string|N/A |
  
**Returns**:  
`string`  
The string in base64 format
  
**Possible Exceptions**:  
`SourceNullException`  

**Example**:  
~~~C#

--- RESULT ---
~~~
## ToBytes
_Full Namespace_:  
`MasterExtensionKit.Core.Converters`

**Description**:  
Converts the given string to a byte array

**Signature(s)**:  
`source.ToBytes()`  

**Parameters**:

|Name |Type |Description |Default |
|-----|------|------|------|
|source |`string` |The Source string|N/A |
  
**Returns**:  
`byte[]`  
The byte array of the given string
  
**Possible Exceptions**:  
`SourceNullException`  
`SourceEmptyException`

**Example**:  
~~~C#

--- RESULT ---
~~~
## ToCamelCase
_Full Namespace_:  
`MasterExtensionKit.Core.Converters`

**Description**:  
Converts the given string to Camel Case Style  
NOTE: _Removes all non-alphaNumeric Characters_

**Signature(s)**:  
`source.ToCamelCase()`  

**Parameters**:

|Name |Type |Description |Default |
|-----|------|------|------|
|source |`string` |The Source string|N/A |
  
**Returns**:  
`string`  
The modified string
  
**Possible Exceptions**:  
`SourceNullException`  

**Example**:  
~~~C#

--- RESULT ---
~~~
## ToDateTime
_Full Namespace_:  
`MasterExtensionKit.Core.Converters`

**Description**:  
 Attempts to convert a string to a DateTime object

**Signature(s)**:  
`source.ToDateTime()`  

**Parameters**:

|Name |Type |Description |Default |
|-----|------|------|------|
|source |`string` |The Source string|N/A |
  
**Returns**:  
`DateTime?`  
A nullable DateTime Object set to the provided string date and time
  
**Possible Exceptions**:  
`SourceNullException`  
`SourceEmptyException`

**Example**:  
~~~C#

--- RESULT ---
~~~
## ToDecimal
_Full Namespace_:  
`MasterExtensionKit.Core.Converters`

**Description**:  
Convert a string to an decimal

**Signature(s)**:  
`source.ToDecimal(bool ignoreError)`  

**Parameters**:

|Name |Type |Description |Default |
|-----|------|------|------|
|source |`string` |The Source string|N/A |
|ignoreError |`bool` |Flag to ignore exception errors|True |
  
**Returns**:  
`decimal?`  
A nullable decimal
  
**Possible Exceptions**:  
`SourceNullException`  
`ConversionFailureException`

**Example**:  
~~~C#

--- RESULT ---
~~~
## ToEnum
_Full Namespace_:  
`MasterExtensionKit.Core.Converters`

**Description**:  
Converts a string to an enum

**Signature(s)**:  
`source.ToEnum<T>(bool ignoreError)`  

**Parameters**:

|Name |Type |Description |Default |
|-----|------|------|------|
|source |`string` |The Source string|N/A |
|T |`T` of type struct |This is the enum you will convert too |N/A |
|ignoreError |`bool` |Flag to ignore exception errors|True |
  
**Returns**:  
`T`  
The enum's value in an enum object
  
**Possible Exceptions**:  
`SourceNullException`  
`EnumNotFoundFromStringException`

**Example**:  
~~~C#

--- RESULT ---
~~~
## ComputeHash
_Full Namespace_:  
`MasterExtensionKit.Core.Converters`

**Description**:  
Computes the hash of the string using a specified hash algorithm  
NOTE: _Uses [MasterExtensionKit.Core.Enumerations.HashType](https://github.com/jnhaffey/MasterExtensionKit/wiki/Enumerations)_

**Signature(s)**:  
`source.ComputeHash(HashType hashType)`  

**Parameters**:

|Name |Type |Description |Default |
|-----|------|------|------|
|source |`string` |The Source string|N/A |
|hashType |`HashType` |The Hash you want return |HashType.MD5 |
  
**Returns**:  
`string`  
The resulting hash or an empty string on error
  
**Possible Exceptions**:  
`SourceNullException`  
`SourceEmptyException`

**Example**:  
~~~C#

--- RESULT ---
~~~
## ToInteger
_Full Namespace_:  
`MasterExtensionKit.Core.Converters`

**Description**:  
Convert a string to an integer

**Signature(s)**:  
`source.ToInteger(bool ignoreError)`  

**Parameters**:

|Name |Type |Description |Default |
|-----|------|------|------|
|source |`string` |The Source string|N/A |
|ignoreError |`bool` |Flag to ignore exception errors|True |
  
**Returns**:  
`int?`  
A nullable integer
  
**Possible Exceptions**:  
`SourceNullException`  
`SourceEmptyException`

**Example**:  
~~~C#

--- RESULT ---
~~~
## ToPascalCase
_Full Namespace_:  
`MasterExtensionKit.Core.Converters`

**Description**:  
Converts the given string to Pascal Case Style

**Signature(s)**:  
`source.ToPascalCase()`  

**Parameters**:

|Name |Type |Description |Default |
|-----|------|------|------|
|source |`string` |The Source string|N/A |
  
**Returns**:  
`string`  
The modified string
  
**Possible Exceptions**:  
`SourceNullException`  
`SourceEmptyException`

**Example**:  
~~~C#

--- RESULT ---
~~~
## ToProperCase
_Full Namespace_:  
`MasterExtensionKit.Core.Converters`

**Description**:  
Converts the given string to Proper Case Style

**Signature(s)**:  
`source.ToProperCase()`  

**Parameters**:

|Name |Type |Description |Default |
|-----|------|------|------|
|source |`string` |The Source string|N/A |
  
**Returns**:  
`string`  
The modified string
  
**Possible Exceptions**:  
`SourceNullException`  
`SourceEmptyException`

**Example**:  
~~~C#

--- RESULT ---
~~~
---
## Encrypt
_Full Namespace_:  
`MasterExtensionKit.Core.Functions`

**Description**:  
Encrypts the given string using the provided key

**Signature(s)**:  
`source.Encrypt(string key)`  

**Parameters**:

|Name |Type |Description |Default |
|-----|------|------|------|
|source |`string` |The Source string |N/A |
|key |`string` |The key to use to encrypt |N/A |
  
**Returns**:  
`string`  
The encrypted string
  
**Possible Exceptions**:  
`SourceNullException`  
`ArgumentException`

**Example**:  
~~~C#

--- RESULT ---
~~~
## Decrypt
_Full Namespace_:  
`MasterExtensionKit.Core.Functions`

**Description**:  
Decrypts the given string using the provided key

**Signature(s)**:  
`source.Decrypt(string key)`  

**Parameters**:

|Name |Type |Description |Default |
|-----|------|------|------|
|source |`string` |The Source string |N/A |
|key |`string` |The key to use to decrypt |N/A |
  
**Returns**:  
`string`  
The decrypted string
  
**Possible Exceptions**:  
`SourceNullException`  
`ArgumentException`

**Example**:  
~~~C#

--- RESULT ---
~~~
## GetWordCount
_Full Namespace_:  
`MasterExtensionKit.Core.Functions`

**Description**:  
Gets the word count for the given string

**Signature(s)**:  
`source.GetWordCount()`  

**Parameters**:

|Name |Type |Description |Default |
|-----|------|------|------|
|source |`string` |The Source string|N/A |
  
**Returns**:  
`int`  
The count of words
  
**Possible Exceptions**:  
`SourceNullException`  

**Example**:  
~~~C#

--- RESULT ---
~~~
## RemoveAlpha
_Full Namespace_:  
`MasterExtensionKit.Core.Functions`

**Description**:  
Will remove all alpha characters from within the given string

**Signature(s)**:  
`source.RemoveAlpha()`  

**Parameters**:

|Name |Type |Description |Default |
|-----|------|------|------|
|source |`string` |The Source string|N/A |
  
**Returns**:  
`string`  
The modified string value
  
**Possible Exceptions**:  
`SourceNullException`  

**Example**:  
~~~C#

--- RESULT ---
~~~
## RemoveNonAlphaNumeric
_Full Namespace_:  
`MasterExtensionKit.Core.Functions`

**Description**:  
Will remove all non-alphanumeric characters from within the given string

**Signature(s)**:  
`source.RemoveNonAlphaNumeric()`  

**Parameters**:

|Name |Type |Description |Default |
|-----|------|------|------|
|source |`string` |The Source string|N/A |
  
**Returns**:  
`string`  
The modified string value
  
**Possible Exceptions**:  
`SourceNullException`  

**Example**:  
~~~C#

--- RESULT ---
~~~
## RemoveNumeric
_Full Namespace_:  
`MasterExtensionKit.Core.Functions`

**Description**:  
Will remove all number characters from within the given string

**Signature(s)**:  
`source.RemoveNumeric()`  

**Parameters**:

|Name |Type |Description |Default |
|-----|------|------|------|
|source |`string` |The Source string|N/A |
  
**Returns**:  
`string`  
The modified string value
  
**Possible Exceptions**:  
`SourceNullException`  

**Example**:  
~~~C#

--- RESULT ---
~~~
## Repeat
_Full Namespace_:  
`MasterExtensionKit.Core.Functions`

**Description**:  
Will repeat the given string the given count times

**Signature(s)**:  
`source.Repeat(int count)`  

**Parameters**:

|Name |Type |Description |Default |
|-----|------|------|------|
|source |`string` |The Source string|N/A |
|count |`int` |The number of times to repeat the string |N/A |
  
**Returns**:  
`string`  
The modified string value
  
**Possible Exceptions**:  
`SourceNullException`  
`ArgumentNullException`  
`UnknownOrUnsupportedOptionException`

**Example**:  
~~~C#

--- RESULT ---
~~~
## SaveToFile
_Full Namespace_:  
`MasterExtensionKit.Core.Functions`

**Description**:  
Saves the string value to a given file

**Signature(s)**:  
`source.SaveToFile(string fileName, bool append, Encoding encoderType)`  

**Parameters**:

|Name |Type |Description |Default |
|-----|------|------|------|
|source |`string` |The Source string|N/A |
|fileName |`string` |The Location and file name to use |N/A |
|append |`bool` |Flag to append the file, if it exists |false |
|encoderType |`Encoding` |The encoding type to use|null |
  
**Returns**:  
`bool`  
True or false indicating if the file was saved successfully
  
**Possible Exceptions**:  
`SourceNullException`  
`ArgumentNullException`

**Example**:  
~~~C#

--- RESULT ---
~~~
---
## ReadFromFile
_Full Namespace_:  
`MasterExtensionKit.Core.Helpers`

**Description**:  
Reads all data from a given file

**Signature(s)**:  
`StringHelpers.ReadFromFile(out string returnValue, string fileName, Encoding encodingType)`  

**Parameters**:

|Name |Type |Description |Default |
|-----|------|------|------|
|returnValue |`string` |The string value being returned|N/A |
|fileName |`string` |The Location and file name to use |N/A |
|encoderType |`Encoding` |The encoding type to use|null |
  
**Returns**:  
`void`
Value is returned via out reference parameter
  
**Possible Exceptions**:  
`ArgumentNullException`  

**Example**:  
~~~C#

--- RESULT ---
~~~
---
## ContainsCultureInvariant
_Full Namespace_:  
`MasterExtensionKit.Core.Validations`

**Description**:  
Evaluates if the given string is contained in the source string while ignoring culture

**Signature(s)**:  
`source.ContainsCultureInvariant(string contains)`  

**Parameters**:

|Name |Type |Description |Default |
|-----|------|------|------|
|source |`string` |The Source string|N/A |
|contains |`string` |The string to look for|N/A |
  
**Returns**:  
`bool`  
True or False if passes evaluation
  
**Possible Exceptions**:  
None

**Example**:  
~~~C#

--- RESULT ---
~~~
## EqualsCultureInveriant
_Full Namespace_:  
`MasterExtensionKit.Core.Validations`

**Description**:  
Evaluates if two string are equal while ignoring culture

**Signature(s)**:  
`source.EqualsCultureInveriant(string equals)`  

**Parameters**:

|Name |Type |Description |Default |
|-----|------|------|------|
|source |`string` |The Source string |N/A |
|equals |`string` |The string to look for |N/A |
  
**Returns**:  
`bool`  
True or False if passes evaluation
  
**Possible Exceptions**:  
None

**Example**:  
~~~C#

--- RESULT ---
~~~
## HasValue
_Full Namespace_:  
`MasterExtensionKit.Core.Validations`

**Description**:  
Will validate if a string has any value

**Signature(s)**:  
`source.HasValue()`  

**Parameters**:

|Name |Type |Description |Default |
|-----|------|------|------|
|source |`string` |The Source string|N/A |
  
**Returns**:  
`bool`  
True or False if passes evaluation
  
**Possible Exceptions**:  
None

**Example**:  
~~~C#

--- RESULT ---
~~~
## IsGuid
_Full Namespace_:  
`MasterExtensionKit.Core.Validations`

**Description**:  
Will validate if a string is a valid Guid

**Signature(s)**:  
`source.IsGuid()`  

**Parameters**:

|Name |Type |Description |Default |
|-----|------|------|------|
|source |`string` |The Source string|N/A |
  
**Returns**:  
`bool`  
True or False if passes evaluation
  
**Possible Exceptions**:  
`SourceNullException`  

**Example**:  
~~~C#

--- RESULT ---
~~~
## IsNumeric
_Full Namespace_:  
`MasterExtensionKit.Core.Validations`

**Description**:  
Will validate if a string is a number

**Signature(s)**:  
`source.IsNumeric()`  

**Parameters**:

|Name |Type |Description |Default |
|-----|------|------|------|
|source |`string` |The Source string|N/A |
  
**Returns**:  
`bool`  
True or False if passes evaluation
  
**Possible Exceptions**:  
`SourceNullException`  
`MinimumDoubleLimitException`  
`MaximumDoubleLimitException`

**Example**:  
~~~C#

--- RESULT ---
~~~
## IsValidEmail
_Full Namespace_:  
`MasterExtensionKit.Core.Validations`

**Description**:  
Evaluates if string is a valid Email Address

**Signature(s)**:  
`source.IsValidEmail(string format)`  

**Parameters**:

|Name |Type |Description |Default |
|-----|------|------|------|
|source |`string` |The Source string|N/A |
|format |`string` |The regular expression to validate against|`^[\w-\.]+@([\w-]+\.)+[\w-]{2,4}$` |
  
**Returns**:  
`bool`  
True or False if passes evaluation
  
**Possible Exceptions**:  
`SourceNullException`  

**Example**:  
~~~C#

--- RESULT ---
~~~
## IsValidIpAddress
_Full Namespace_:  
`MasterExtensionKit.Core.Validations`

**Description**:  
Evaluates if the given string is a valid IP Address  
NOTE: _Supports 0.0.0.0 - 255.255.255.255_

**Signature(s)**:  
`source.IsValidIpAddress()`  

**Parameters**:

|Name |Type |Description |Default |
|-----|------|------|------|
|source |`string` |The Source string|N/A |
  
**Returns**:  
`bool`  
True or False if passes evaluation
  
**Possible Exceptions**:  
`SourceNullException`  

**Example**:  
~~~C#

--- RESULT ---
~~~
## IsValidPostalCode
_Full Namespace_:  
`MasterExtensionKit.Core.Validations`

**Description**:  
Evaluates the given string to validate as a postal code for the provided country  
NOTE: _Using [MasterExtensionKit.Core.Enumerations.Country](https://github.com/jnhaffey/MasterExtensionKit/wiki/Enumerations)_

**Signature(s)**:  
`source.IsValidPostalCode(Country countryToValidate)`  

**Parameters**:

|Name |Type |Description |Default |
|-----|------|------|------|
|source |`string` |The Source string|N/A |
|countryToValidate |`Country` |The country to evaluate against |N/A |
  
**Returns**:  
`bool`  
True or False if passes evaluation
  
**Possible Exceptions**:  
`SourceNullException`  
`ArgumentNullException`  
`UnknownOrUnsupportedOptionException`

**Example**:  
~~~C#

--- RESULT ---
~~~