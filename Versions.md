**Version**: 2.1.0  
**Release Date**: TBD  
**Changes**:  
* __Added__:
	* MasterExtensionKit.Core.Strings.Validations
		* Moved ContainsCultureInvariant from Functions
		* Moved EqualsCultureInveriant from Functions  
* __Updated__:
	* MasterExtensionKit.Core.Strings.Converters
		* Renamed ComputeHash => ToHash  
	* MasterExtensionKit.Core.Strings.Functions
		* Changed Encrypt and Decrypt to throw SourceNullExceptions when the source is null (previously throw ArgumentException)
* __Removed__:
	* MasterExtensionKit.Core.Strings.Functions
		* Moved ContainsCultureInvariant to Validations
		* Moved EqualsCultureInveriant to Validations  

**Version**: 2.0.0  
**Release Date**: 15-5-2016  
**Changes**:  
__NOTE:__ _A full restructuring of the project has been done_
* __Added__:
	* MasterExtensionKit.Core.Attributes
		* EnumGuidAttribute
	* MasterExtensionKit.Core.Collections.Functions
		* Compare
		* DistinctBy
		* FilterExact
		* Filter
		* OrderByAscending
		* OrderByDescending
		* Page
		* Range
		* Search
    * MasterExtensionKit.Core.Enums 
    	* GetGuid 
    	* GetEnumValue  
	* MasterExtensionKit.Core.Exception
		* EnumNotFoundFromGuidException
		* EnumNotFoundFromStringException
		* MaximumDoubleLimitException
		* MinimumDOubleLimitException
		* PageOutOfRangeException
		* PropertyNotFoundException
		* SourceEmptyException
		* SourceNullException
		* UnknownOrUnsupportedOptionException
	* MasterExtension.Core.Helpers
		* Helpers
	* MasterExtension.Core.Models
		* CollectionCompareResults
	* MasterExtension.Core.Object.Validations
		* IsNull
	* MasterExtension.Core.StringBuilders
		* ApendIf
		* AppendLineIf
	* MasterExtensionKit.Core.String.Converters
		* FromBase64
		* ToBase64
		* ToBytes
		* ToCamelCase
		* ToDateTime
		* ToDecimal
		* ToEnum
		* ToHash
		* ToPascalCase
		* ToProperCase
	* MasterExtensionKit.Core.String.Functions
		* ContainsCultureInvariant
		* EqualsCultureInveriant
		* GetWordCount
		* RemoveAlpha
		* RemoveNonAlphaNumeric
		* RemoveNumeric
		* Repeat
		* SaveToFile
	* MasterExtensionKit.Core.String.Helpers
		* StringHelpers
	* MasterExtensionKit.Core.String.Validations
		* HasValue
		* IsGuid
		* IsValidIpAddress
	* Unit Testing for all Extensions
* __Updated__:
    * MasterExtensionKit.Core.Attributes
    	* EnumDescriptionAttribute
	* MasterExtensionKit.Core.Collections.Functions
		* ShuffleEnumerable
		* WhereIfEnumerable (IEnumerable & IQuerable)
	* MasterExtensionKit.Core.Datetimes.Functions
		* Age
		* StartOfWeek
	* MasterExtensionKit.Core.Datetimes.Validations
		* IsWeekend
	* MasterExtensionKit.Core.Enumerations
		* Country
		* HashType
	* MasterExtensionKit.Core.Enums.Functions
    	* GetDescription
	* MasterExtensionKit.Core.Exception
		* ConversionFailureException
	* MasterExtensionKit.Core.Numbers.Validations
    	* IsEven
		* IsGreaterThan
		* IsGreaterThanOrEqual
		* IsLessThan
		* IsLessThanOrEqual
		* IsOdd
	* MasterExtensionKit.Core.String.Converters
		* ToHash
		* ToInteger
    * MasterExtensionKit.Core.String.Enumerations
    	* Country
    	* HashType
	* MasterExtensionKit.Core.String.Functions
    	* Encrypt
		* Decrypt
	* MasterExtensionKit.Core.String.Validations
    	* IsNumeric
		* IsValidEmail
		* IsValidPostalCode
	* Unit Testing for all Extensions
* __Removed__:
	* MasterExtensionKit.Core.String.Converters
		* ToTextStyle
	* MasterExtensionKit.Core.String.Validations
		* ComputeHash

**Version**: 1.1.0  
**Release Date**: Deverted to Version 2.0.0  
**Changes**:  
* __Added__:  
	* MasterExtensionKit.Enumerations.Attributes
		* EnumGuidAttribute 
    * MasterExtensionKit.Enumerations.Functions 
    	* GetGuid 
    	* GetEnumValue  
	* MasterExtensionKit.String.Validations
		* HasValue
		* IsGuid
		* IsValidIpAddress
	* MasterExtensionKit.String.Functions
		* ToDateTime
* __Updated__:
	* MasterExtensionKit.Enumerations.Attributes
		* Prevented Multiple Instances of EnumDescriptionAttribute  
* __Removed__:
	* None  

**Version**: 1.0.0  
**Release Date**: 24-04-2016  
**Changes**:  
* __Added__:  
	* MasterExtensionKit.Collections.Functions
		* ShuffleEnumerable
		* WhereIfEnumerable
	* MasterExtensionKit.Core.Exception
		* ConversionFailure
	* MasterExtensionKit.Datetimes.Functions
		* Age
		* StartOfWeek
	* MasterExtensionKit.Datetimes.Validations
		* IsWeekend
    * MasterExtensionKit.Enumerations.Attributes
    	* EnumDescription
	* MasterExtensionKit.Enumerations.Functions
    	* GetDescription
	* MasterExtensionKit.Numerics.Validations
    	* IsEven
		* IsOdd
		* IsGreaterThan
		* IsGreaterThanOrEqual
		* IsLessThan
		* IsLessThanOrEqual
	* MasterExtensionKit.String.Converters
		* ToHash
		* ToInteger
		* ToTextStyle
    * MasterExtensionKit.String.Enumerations
    	* Country
    	* HashType
	* MasterExtensionKit.String.Functions
    	* Encrypt
		* Decrypt
	* MasterExtensionKit.String.Validations
    	* ToInteger
		* ToPascolCase
		* ToCamelCase
		* ToProperCase
		* ComputeHash
	* MasterExtensionKit.String.Validations
    	* IsNumeric
		* IsValidEmail
		* IsValidPostalCode
* __Updated__:
	* None  
* __Removed__:
	* None  