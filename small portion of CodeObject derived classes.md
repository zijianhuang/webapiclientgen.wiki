1. CodeDOM features applicable to TypeScript but not supported in TypeScriptCodeDom

1. CodeCastExpression
1. CodeGotoStatement
1. CodeLabeledStatement
1. CodeMemberMethod.TypeParameters

**Remarks:**
If you need to utilize these CodeDOM features for generating TypeScript codes, please raise some [issues](https://webapiclientgen.codeplex.com/workitem/list/basic) or vote existing ones. Alternatively you may download the source codes and add the feature needed. For quick fix, you may just use CodeSnippetExpression or CodeSnippetStatement.

1. CodeDOM features not applicable to TypeScript

1. CodeDefaultValueExpression
1. CodeDirectionExpression
1. CodePropertySetValueReferenceExpression
1. CodeEntryPointMethod
1. Nested CodeTypeDeclaration
1. CodeTypeConstructor. Static constructor could has another approach as described in https://github.com/Microsoft/TypeScript/issues/265

#1. Events
1. CodeEventReferenceExpression
1. CodeAttachEventStatement
1. CodeRemoveEventStatement
1. CodeDelegateCreateExpression
1. CodeDelegateInvokeExpression

Events in Javascript are basically HTML DOM things, and TypeScript hasn't got its own event bus.