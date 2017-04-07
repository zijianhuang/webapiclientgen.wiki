Prior to version 1.7, property names and function names of TypeScript codes generated are the exact matches to the respective C1. codes of Web API. If the C1. codes follow the naming conventions of .NET class libraries, you will have pascal casing for property names and function names. This is somehow at odd against the [camel casing convention](https://github.com/Microsoft/TypeScript/wiki/Coding-guidelines) in javascript and JSON.

If the Web front end developers are from C1. background, this is not a problem, since they are getting used to pascal casing. And by default Web API scaffolding codes generated JSON objects with property names exactly matching to the property names of POCO.

However, front-end developers from the other backgrounds might prefer the camel casing convention, and it is better to let the team decide what casing to use. Since version 1.7, WebApiClientGen optionally supports camelCasing when generating TypeScript codes. 

In the CodeGen config:
{code:javascript}
{
    "ClientLibraryProjectFolderName": "DemoWebApi.ClientApi",
    "ExcludedControllerNames": [
        "DemoWebApi.Controllers.Account"
    ],
    "GenerateBothAsyncAndSync": true,
    "TypeScriptFolder": "ClientApi",
    "DataModelAssemblyNames": [
        "DemoWebApi.DemoData", "DemoWebApi"
    ],
    "CherryPickingMethods": 1,
    "CamelCase" :  true
}
{code:javascript}

If CamelCase=true, the TypeScript codes generated will conform to the camelCasing convention of javascript.

If CamelCase=false, no camelCasing will be carried out upon property names and function names.

If CamelCase is not defined, WebApiClientGen will check whether 
{code:c#}
GlobalConfiguration.Configuration.Formatters.JsonFormatter.SerializerSettings.ContractResolver is Newtonsoft.Json.Serialization.CamelCasePropertyNamesContractResolver
{code:c#}
If [CamelCasePropertyNamesContractResolver is in the pipeline](https://webapiclientgen.codeplex.com/SourceControl/latest#DemoWebApi/App_Start/WebApiConfig.cs), camelCasing will be used. If not, no camelCasing transformation to TypeScript codes will be carried out.

**Hint:**
The data binding of Web API through JSON objects and JSON.NET is case insensitive during deserialization.

**Remarks:**
If you have been using WebApiClientGen prior to version 1.7, your existing applications won't be broken, and you may continue to use PascalCasing in your TypeScript codes. However, if you decide to use camelCasing from now on, you will have to modify your TypeScript client codes, because the design time validation and compile time validation are case sensitive. 


**References:**
[WebAPI camelCasing JSON](http://odetocode.com/blogs/scott/archive/2013/03/25/asp-net-webapi-tip-3-camelcasing-json.aspx)

