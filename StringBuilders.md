# StringBuilders  
## AppendIf
_Full Namespace_:  
`MasterExtensionKit.Core.StringBuilders.Functions`

**Description**:  
Conditionally Append to a StringBuilder

**Signature(s)**:  
`source.AppendIf(bool condition, string value)`  

**Parameters**:

|Name |Type |Description |Default |
|-----|------|------|------|
|source |`StringBuilder` |The Source StringBuilder|N/A |
|condition |`bool` |The flag to include or skip |N/A |
|value |`string` |The string value to append |N/A |
  
**Returns**:  
`StringBuilder`  
The updated stringbuilder source
  
**Possible Exceptions**:  
`SourceNullException`  

**Example**:  
~~~C#
StringBuilder myStringBuilder = new StringBuilder();
var result1 = myStringBuilder.ApendIf(10 > 100, "The World is upsidedown");
var result2 = myStringBuilder.AppendIf(10 < 100, "Everything is right in the world");

--- RESULT ---
result1.ToString() => String.Empty;
result2.ToString() => "Everything is right in the world"
~~~
## AppendLineIf
_Full Namespace_:  
`MasterExtensionKit.Core.StringBuilders.Functions`

**Description**:  
Conditionally AppendLine to a StringBuilder

**Signature(s)**:  
`source.AppendLineIf(bool condition, string value)`  

**Parameters**:

|Name |Type |Description |Default |
|-----|------|------|------|
|source |`StringBuilder` |The Source StringBuilder|N/A |
|condition |`bool` |The flag to include or skip |N/A |
|value |`string` |The string value to append |N/A |
  
**Returns**:  
`StringBuilder`  
The updated stringbuilder source
  
**Possible Exceptions**:  
`SourceNullException`  

**Example**:  
~~~C#
StringBuilder myStringBuilder = new StringBuilder();
var result1 = myStringBuilder.ApendIf(10 > 100, "The World is upsidedown");
var result2 = myStringBuilder.AppendIf(10 < 100, "Everything is right in the world");

--- RESULT ---
result1.ToString() => String.Empty;
result2.ToString() => "Everything is right in the world" + Environment.NewLine
~~~