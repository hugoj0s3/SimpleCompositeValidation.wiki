The summary message is an optional setting and when it set up it will be the first message in the failure list.

```csharp 
var compositeValidation = new CompositeValidation<Document>(DocumentObject, "Document", formatSummaryMessage: "{0} is not valid");
```
According to example If it is invalid the first failure message will be "Document is not valid"

```csharp 
var compositeValidationChild = CompositeValidation<Document>(ChildDocument, "ChildDocument", formatSummaryMessage: "{0} is not valid");

var compositeValidationParent = CompositeValidation<Document>(MainDocument, "Document").Add(compositeValidationChild, x => x.Child);
```

If you nest composite validation and the nested composite validation has a summary message the parent composite object will only add the summary message when the update is invoked, if not all failure of the nested object is added in the parent. 

