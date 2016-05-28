# Helpers  
**Special Section**:  
This namespace does not hold extension methods.  
You will find 'helper methods' because they work with objects that cannot be extended.  
The two helper methods in this namespace are likely to be moved to a new namespace, _MasterExtensionKit.Core.File_, in a future release.

## GetTextFileEncoding
_Full Namespace_:  
`MasterExtensionKit.Core.Helpers`

**Description**:  
Gets the Encoding of document by analyzing its byte order mark (BOM)  
NOTE: _Defaults to ASCII if detection fails._

**Signature(s)**:  
`helpers.GetTextFileEncoding(string fileName)`  

**Parameters**:

|Name |Type |Description |Default |
|-----|------|------|------|
|fileName |`string` |The location and file to evaluate |N/A |
  
**Returns**:  
`Encoding`  
The detected encoding type
  
**Possible Exceptions**:  
Any exception possible with File  

**Example**:  
_Assume the file C:\TestFile.txt exists and it was encoded using ASCII_
~~~C#
var result = helpers.GetTextFileEncoding("C:\TestFile.txt");

--- RESULT ---
result => Encoding.ASCII
~~~
## GetEncoding
_Full Namespace_:  
`MasterExtensionKit.Core.Helpers`

**Description**:  
Gets the Encoding of document by peeking at the file

**Signature(s)**:  
`helpers.GetEncoding(string fileName)`  

**Parameters**:

|Name |Type |Description |Default |
|-----|------|------|------|
|fileName |`string` |The location and file to evaluate |N/A |
  
**Returns**:  
`Encoding`  
The file's encoding type
  
**Possible Exceptions**:  
Any exception possible with File  

**Example**:  
_Assume the file C:\TestFile.txt exists and it was encoded using ASCII_
~~~C#
var result = helpers.GetTextFileEncoding("C:\TestFile.txt");

--- RESULT ---
result => Encoding.ASCII
~~~