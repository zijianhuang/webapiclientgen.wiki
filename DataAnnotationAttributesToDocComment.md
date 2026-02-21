# Data Annotation Attributes to Doc Comment for TypeScript Codes
The doc comments generated help programmers to recognize the data constraints during programming, especially when having a decent editor like VS Code.

1. System.ComponentModel.DataAnnotations.RequiredAttribute: Required
1. System.Text.Json.Serialization.JsonRequiredAttribute: Required
1. System.ComponentModel.DataAnnotations.RangeAttribute: Range: inclusive between {0} and {1}
1. System.ComponentModel.DataAnnotations.MaxLengthAttribute: Max length: {0}
1. System.ComponentModel.DataAnnotations.MinLengthAttribute: Min length: {0}
1. System.ComponentModel.DataAnnotations.LengthAttribute: Length min: {0}, max: {1}
1. System.ComponentModel.DataAnnotations.StringLengthAttribute: String length: inclusive between {0} and {1}
1. System.ComponentModel.DataAnnotations.DataTypeAttribute: Data type: {0}
1. System.ComponentModel.DataAnnotations.RegularExpressionAttribute: Regex pattern: {0}
1. System.ObsoleteAttribute: `$"@deprecated {obsoleteAttr.Message}" + (obsoleteAttr.IsError ? " ~ Is Error." : string.Empty)`

Angular Reactive Forms provide built-in structure for runtime data validation, WebApiClientGen support it comprehensively through transforming some attributes and .NET numeric types, so you can replicate many server side validations to client side. This will greatly improve DX and UX:
* [Angular Reactive Forms with for client side validation](https://github.com/zijianhuang/webapiclientgen/wiki/Angular-Reactive-Forms)

