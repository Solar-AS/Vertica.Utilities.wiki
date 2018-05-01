## "Wrong"

```csharp
string qs = "?key1=" + "value1" + "&key2=" + "value2" + "&key3=" + "value3_1,value3_2";
qs.Dump("looks alright");

("http://localhost/page.jsp" + qs).Dump("good enough for string concatenation");

UriBuilder b = new UriBuilder("http://localhost/page.jsp");
b.Query = qs;
b.Uri.Dump("Oops, it already did");
b.Uri.PathAndQuery.Dump();

qs = "?key4=" + "I should be / æncøded";
("http://localhost/page.jsp" + qs).Dump("and you got yourself an invalid url");

Uri u = new Uri("http://localhost/page.jsp");
b.Query = qs;
b.Uri.Dump("but the builder could give you a hand");
```

## Right &trade;
```csharp
//var qs = new NameValueCollection(); <-- not anymore

var qs = new KeyValuesCollection
{
	{"key1", "value1"},
	{"key2", "value2"}
};
qs.Add("key3", "value3_1");
qs.Add("key3", "value3_2");

qs.Dump();


("http://localhost/page.jsp" + qs.ToQueryString()).Dump("good enough for string concatenation");

var b = new UriBuilder("http://localhost/page.jsp");
b.Query = qs.ToQuery();
b.Uri.Dump("Good enough for building");
b.Uri.PathAndQuery.Dump();


qs = new KeyValuesCollection();
qs.Add("key4", "I should be & æncød=d");
("http://localhost/page.jsp" + qs.ToQueryString()).Dump("and you got yourself a valid url");

b.Query = qs.ToQuery();
b.Uri.Dump("and you can help the builder");


qs.ToDecodedQueryString().Dump("decode if needed");
```