### To be considered/checked

- Squiz.Classes.ClassFileName instead of own
- Squiz.NamingConventions.ValidFunctionName instead of own
- Squiz.WhiteSpace.CastSpacing instead of own
- PSR2.Files.ClosingTag.NotAllowed instead of Zend.Files.ClosingTag
- SlevomatCodingStandard.ControlStructures.AssignmentInCondition instead of own 
- SlevomatCodingStandard.ControlStructures.LanguageConstructWithParentheses
- SlevomatCodingStandard.ControlStructures.RequireNullCoalesceOperator
- SlevomatCodingStandard.Namespaces.FullyQualifiedClassNameInAnnotation
- SlevomatCodingStandard.Namespaces.NamespaceDeclaration
- SlevomatCodingStandard.PHP.UselessParentheses
- SlevomatCodingStandard.Types.EmptyLinesAroundTypeBraces

### Excluded rules

- PSR12.Functions.NullableTypeDeclaration: Already part of the included more powerful SlevomatCodingStandard.TypeHints.ReturnTypeHintSpacing
- SlevomatCodingStandard.TypeHints.DeclareStrictTypes: We cannot enforce this right now