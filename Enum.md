## C#
All custom enum types are translated to client enum types with the same semantic literals. For example, `DemoWebApi.DemoData.AddressType` is typically translated to `DemoWebApi.DemoData.Client.AddressType` in type declaration and type reference.

[All built-in enum types of .NET Framework and .NET Core](https://docs.microsoft.com/en-us/dotnet/api/system.enum?view=netcore-3.1) are copied over to client codes without change. However, please note, the generated codes include only namespace `System`, so all enum types under this namespace are working fine since the generated codes import namespace `system`. However, if you do use enum types under the other namespaces such as `System.Data.SqlClient.SortOrder`, these enum types will appear in the generated codes, but they cannot be compiled obviously without manually importing respective namespaces.

## TypeScript
All custom enum types are translated to client enum types with the same semantic literals. For example, `DemoWebApi.DemoData.AddressType` is typically translated to `DemoWebApi_DemoData_Client.AddressType` in type declaration and type reference.

[All built-in enum types of .NET Framework and .NET Core](https://docs.microsoft.com/en-us/dotnet/api/system.enum?view=netcore-3.1) are translated to `number` in type reference.

### String Enum

```cs
	[JsonConverter(typeof(Newtonsoft.Json.Converters.StringEnumConverter))]
       // or [System.Text.Json.Serialization.JsonConverter(typeof(System.Text.Json.Serialization.JsonStringEnumConverter))]
	public enum MedicalContraindiationResponseTypeReason
	{

		[System.Runtime.Serialization.EnumMemberAttribute(Value = "Mm")]
		M = 0,

		[System.Runtime.Serialization.EnumMemberAttribute(Value = "Ss")]
		S = 1,

		[System.Runtime.Serialization.EnumMemberAttribute(Value = "Pp")]
		P = 2,

		[System.Runtime.Serialization.EnumMemberAttribute(Value = "I")]
		I = 3,

		[System.Runtime.Serialization.EnumMemberAttribute(Value = "A")]
		A = 4,
	}
```

will be transformed to:
```ts
export enum MedicalContraindiationResponseTypeReason { M = "Mm", S = "Ss", P = "Pp", I = "I", A = "A" }
```