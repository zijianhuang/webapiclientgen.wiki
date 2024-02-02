## [CodeDOM features](https://learn.microsoft.com/en-us/dotnet/api/system.codedom) applicable to TypeScript but not supported in TypeScriptCodeDom

1. CodeGotoStatement
1. CodeLabeledStatement

**Remarks:**

If you need to utilize these CodeDOM features for generating TypeScript codes, please raise some [issues](https://github.com/zijianhuang/webapiclientgen/issues) or vote existing ones. Alternatively you may download the source codes and add the feature needed. For quick fix, you may just use CodeSnippetExpression or CodeSnippetStatement.

## CodeDOM features not applicable to TypeScript

1. CodeAttributeArgument, CodeAttributeArgumentCollection
1. CodeCatchClauseCollection
1. CodeDefaultValueExpression
1. CodeChecksumPragma
1. CodeDirectionExpression
1. CodeDirective, CodeDirectiveCollection
1. CodeLinePragma
1. CodeMemberEvent
1. CodePropertySetValueReferenceExpression
1. CodeSnippetCompileUnit
1. CodeTypeDelegate
1. CodeEntryPointMethod
1. FieldDirection
1. CodeTypeConstructor. Static constructor could has another approach as described in https://github.com/Microsoft/TypeScript/issues/265
1. [CodeNamespaceImport](https://learn.microsoft.com/en-us/dotnet/api/system.codedom.codenamespaceimport?view=dotnet-plat-ext-8.0) currently I am using code snippet.
1. [CodePropertySetValueReferenceExpression](https://learn.microsoft.com/en-us/dotnet/api/system.codedom.codepropertysetvaluereferenceexpression?view=dotnet-plat-ext-8.0)
1. CodeMemberMethod.TypeParameters
1. Nested CodeTypeDeclaration

### Events
1. CodeEventReferenceExpression
1. CodeAttachEventStatement
1. CodeRemoveEventStatement
1. CodeDelegateCreateExpression
1. CodeDelegateInvokeExpression

Events in Javascript are basically HTML DOM things, and TypeScript hasn't got its own event bus.