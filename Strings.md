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
string myString = "VGhlIHF1aWNrIGJyb3duIGZveCBqdW1wcyBvdmVyIGEgbGF6eSBkb2c=";
var result = myString.FromBase64();

--- RESULT ---
result => "The quick brown fox jumps over a lazy dog"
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
string myString = "The quick brown fox jumps over a lazy dog";
var result = myString.ToBase64();

--- RESULT ---
result => "VGhlIHF1aWNrIGJyb3duIGZveCBqdW1wcyBvdmVyIGEgbGF6eSBkb2c="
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
string myString = "The quick brown fox jumps over a lazy dog";
var result = myString.ToBytes();

--- RESULT ---
result => byte[] { 84, 0, 104, 0, 101, 0, 32, 0, 113, 0, 117, 0, 105, 0, 99, 0, 107, 0, 32, 0, 98, 0, 114, 0, 111, 0, 119, 0, 110, 0, 32, 0, 102, 0, 111, 0, 120, 0, 32, 0, 106, 0, 117, 0, 109, 0, 112, 0, 115, 0, 32, 0, 111, 0, 118, 0, 101, 0, 114, 0, 32, 0, 97, 0, 32, 0, 108, 0, 97, 0, 122, 0, 121, 0, 32, 0, 100, 0, 111, 0, 103, 0 }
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
string myString = "The quick brown fox jumps over a lazy dog";
var result = myString.ToCamelCase();

--- RESULT ---
result => "theQuickBrownFoxJumpsOverALazyDog"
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
string firstDate = "13/12/2000";    // MOST OTHER FORMAT
string secondDate = "12/13/2000";   // UNITED STATES FORMAT

var result1 = firstDate.ToDateTime();
var result2 = secondDate.ToDateTime();

--- RESULT ---
result1 => DateTime("12/13/2000 00:00:00.0");
result2 => DateTime("12/13/2000 00:00:00.0");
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
string firstNumber = "25.567";
string secondNumber = "50";

var result1 = firstNumber.ToDecimal();
var result2 = secondNumber.ToDecimal();

--- RESULT ---
result1 => 25.567
result2 => 50.0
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
public enum UserType
{
    NONE = 0,
    ADMINISTRATOR = 1,
    MANAGER = 2,
    CONSULTANT = 3
}

string admin = "Administrator";
var result = admin.ToEnum<UserType>();

--- RESULT ---
result => UserType.ADMINISTERATOR
~~~
## ToHash
_Full Namespace_:  
`MasterExtensionKit.Core.Converters`

**Description**:  
Computes the hash of the string using a specified hash algorithm  
NOTE: _Uses [MasterExtensionKit.Core.Enumerations.HashType](https://github.com/jnhaffey/MasterExtensionKit/wiki/Enumerations)_

**Signature(s)**:  
`source.ToHash(HashType hashType)`  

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
string dataToHash = "I am test data that will be hashed";
var result = dataToHash.ToHash(HashType.MD5);

--- RESULT ---
result => "df1bb7a4f090c13f0d5ae866e9505b86"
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
string numberToConvert = "5";
string decimalToConvert = "5.5";

var result1 = numberToConvert.ToInteger();
var result2 = decimalToConvert.ToInteger();

--- RESULT ---
result1 => 5
result2 => Null (int?)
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
string myString = "The quick brown fox jumps over a lazy dog";
var result = myString.ToPascalCase();

--- RESULT ---
result => "TheQuickBrownFoxJumpsOverALazyDog"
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
string myString = "TheQuickBrownFoxJumpsOverALazyDog";
var result = myString.ToPascalCase();

--- RESULT ---
result => "The quick brown fox jumps over a lazy dog"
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
string myString = "The quick brown fox jumps over a lazy dog";
var result = myString.Encrypt("secret");

--- RESULT ---
result => --ENCRYPTED STRING--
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
string myString = --ENCRYPTED STRING--;
var result = myString.Decrypt("secret");

--- RESULT ---
result => "The quick brown fox jumps over a lazy dog"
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
string myString = "The quick brown fox jumps over a lazy dog";
var result = myString.GetWordCount();

--- RESULT ---
result => 9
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
string myString = "Ny\f9jFzUx+%Y4qtwr/>c1?60j%]_d{KNUJ5%Kn=Bj{'<O,";
var result = myString.RemoveAlpha();

--- RESULT ---
result => "\9+%4/>1?60%]_{5%={'<,"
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
string myString = "Ny\f9jFzUx+%Y4qtwr/>c1?60j%]_d{KNUJ5%Kn=Bj{'<O,";
var result = myString.RemoveAlpha();

--- RESULT ---
result => "Nyf9jFzUxY4qtwrc160jdKNUJ5KnBjO"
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
string myString = "Ny\f9jFzUx+%Y4qtwr/>c1?60j%]_d{KNUJ5%Kn=Bj{'<O,";
var result = myString.RemoveAlpha();

--- RESULT ---
result => "Ny\fjFzUx+%Yqtwr/>c?j%]_d{KNUJ%Kn=Bj{'<O,"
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
string myString = "The quick brown fox jumps over a lazy dog";
var result = myString.Repeat();

--- RESULT ---
result => "The quick brown fox jumps over a lazy dogThe quick brown fox jumps over a lazy dog"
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
string myString = "The quick brown fox jumps over a lazy dog";
var result = myString.SaveToFile("C:\FileToSave.txt");

--- RESULT ---
result => A file will be created at C:\ called FileToSave.txt containning the string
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
string dataInFile;
StringHelper.ReadFromFile(out dataInFile, "C:\FileToSave.txt");

--- RESULT ---
dataInFile => "The quick brown fox jumps over a lazy dog"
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
string myString = "The quick brown fox jumps over a lazy dog";
var result = myString.ContainsCultureInvariant("brown");

--- RESULT ---
result => True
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
string myString = "The quick brown fox jumps over a lazy dog";
var result = myString.EqualsCultureInveriant("brown");

--- RESULT ---
result => False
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
string firstString = String.Empty;
string secondString = "Has Some Value";

var result1 = firstString.HasValue();
var result2 = secondString.HasValue();

--- RESULT ---
result1 => False
result2 => True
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
string GUID_N_FORMAT = "b04219cbf24b4f318a4963362b4e8d4b";
string GUID_D_FORMAT = "b04219cb-f24b-4f31-8a49-63362b4e8d4b";
string GUID_B_FORMAT = "{b04219cb-f24b-4f31-8a49-63362b4e8d4b}";
string GUID_P_FORMAT = "(b04219cb-f24b-4f31-8a49-63362b4e8d4b)";
string GUID_X_FORMAT = "{0xb04219cb,0xf24b,0x4f31,{0x8a,0x49,0x63,0x36,0x2b,0x4e,0x8d,0x4b}}";
string NOT_A_GUID = "HELLO-MOM-HOW-ARE-YOU";

var result1 = GUID_N_FORMAT.IsGuid();
var result2 = GUID_N_FORMAT.IsGuid();
var result3 = GUID_N_FORMAT.IsGuid();
var result4 = GUID_N_FORMAT.IsGuid();
var result5 = GUID_N_FORMAT.IsGuid();
var result6 = GUID_N_FORMAT.IsGuid();

--- RESULT ---
result1 => True
result2 => True
result3 => True
result4 => True
result5 => True
result6 => False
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
string integerString = "5";
string doubleDecimalFloatString = "5.5";
string alphaNumbericString = "ABC123";

var result1 = integerString.IsNumeric();
var result2 = doubleDecimalFloatString.IsNumeric();
var result3 = alphaNumbericString.IsNumeric();

--- RESULT ---
result1 => True
result2 => True
result3 => False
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
string standardEmail = "johndoe@example.com";
string customEmail = "john_doe@example.com";
string invalidEmail = "john*doe@example.com";

var result1 = standardEmail.IsValidEmail();
var result2 = customEmail.IsValidEmail(@"^[\w-\._]+@([\w-]+\.)+[\w-]{2,4}$");
var result3 = invalidEmail.IsValidEmail();

--- RESULT ---
result1 => True
result2 => True
result3 => False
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
string ipAddress1 = "0.0.0.0";
string ipAddress2 = "1.1.1.1";
string ipAddress3 = "254.254.254.254";
string ipAddress4 = "255.255.255.255";

var result1 = ipAddress1.IsValidIpAddress();
var result2 = ipAddress2.IsValidIpAddress();
var result3 = ipAddress3.IsValidIpAddress();
var result4 = ipAddress4.IsValidIpAddress();

--- RESULT ---
result1 => False
result2 => True
result3 => True
result4 => False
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
string postalCodeUSA1 = "12345";
string postalCodeUSA2 = "12345-1234";
string postalCodeUK1 = "SW1A 2JY";
string postalCodeUK2 = "SW1A2JY";

var result1 = postalCodeUSA1.IsValidPostalCode(Country.UNITED_STATES);
var result2 = postalCodeUSA2.IsValidPostalCode(Country.UNITED_STATES);
var result3 = postalCodeUK1.IsValidPostalCode(Country.UNITED_KINGDOM);
var result4 = postalCodeUK2.IsValidPostalCode(Country.UNITED_KINGDOM);

--- RESULT ---
result1 => True
result2 => True
result3 => True
result4 => True
~~~