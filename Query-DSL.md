### Match Query

match queries accept *text/numerics/dates**, analyses them, and constructs a query. For example:

```json
GET /_search
{
    "query": {
        "match" : {
            "message" : "this is a test"
        }
    }
}
```
Note, *message* is the name of a field, you can substitute the name of any field instead.

**match**

The ```match``` query is of type **boolean**. It means that the text provided is analysed and the analysis process constructs a boolean query from the provided text. The ```operator``` flag can be set to ```or``` or ```and``` to control the boolean clauses (defaults to ```or```). The minimum number of optional ```should``` clauses to match can be set using the ```minimum_should_match``` parameter.

The ```analyser``` can be set to control which analyser will perform the analysis process on the text. It defaults to the field explicit mapping definition, or the default search analyser.

The ```lenient``` parameter can be set to ```true``` to ignore exceptions caused by data-type mismatches, such as trying to query a numeric field with a text query string. Defaults to false.

