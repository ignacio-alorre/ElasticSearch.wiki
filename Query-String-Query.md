A query that uses a query parser in order to parse its content. Here is an example:

```scala
GET /_search
{
    "query": {
        "query_string" : {
            "default_field" : "content",
            "query" : "this AND that OR thus"
        }
    }
}
```

The ```query_string``` query parses the input and splits text around operators. Each textual part is analyzed independently of each other. For instance the following query:

```scala
GET /_search
{
    "query": {
        "query_string" : {
            "default_field" : "content",
            "query" : "(new york city) OR (big apple)"
        }
    }
}
```

Will be split into ```new york city``` and ```big apple``` and each part is then analyzed independently by the analyzer configured for the field.

**Note**: Whitespaces are not considered operators, this means that ```new york city``` will be passed "as is" to the analyzer configured for the field. If the field is a ```keyword``` field the analyzer will create a single term ```new york city``` and the query builder will use this term in the query. If you want to query each term separately you need to add explicit operators around the terms (e.g. ```new``` AND ```york``` AND ```city```).

When multiple fields are provided it is also possible to modify how the different field queries are combined inside each textual part using the ```type``` parameter. The possible modes are described here and the default is ```best_fields```.

The ```query_string``` top level parameters include:

* ```query```: The actual query to be parsed. See Query string syntax.

* ```default_field```: The default field for query terms if no prefix field is specified. Defaults to the ```index.query.default_field``` index settings, which in turn defaults to ```*. *``` extracts all fields in the mapping that are eligible to term queries and filters the metadata fields. All extracted fields are then combined to build a query when no prefix field is provided.

* ```default_operator```: The default operator used if no explicit operator is specified. For example, with a default operator of ```OR```, the query ```capital of Hungary``` is translated to ```capital OR of OR Hungary```, and with default operator of ```AND```, the same query is translated to ```capital AND of AND Hungary```. The default value is OR.

* ```analyzer```: The analyzer name used to analyze the query string.

* ```quote_analyzer```: The name of the analyzer that is used to analyze quoted phrases in the query string. For those parts, it overrides other analyzers that are set using the ```analyzer``` parameter or the search_quote_analyzer setting.

* ```allow_leading_wildcard```: When set, ```*``` or ```?``` are allowed as the first character. Defaults to true.

* ```enable_position_increments```: Set to ```true``` to enable position increments in result queries. Defaults to ```true```.

* ```fuzzy_max_expansions```: Controls the number of terms fuzzy queries will expand to. Defaults to ```50```

* ```fuzziness```: Set the fuzziness for fuzzy queries. Defaults to AUTO. See Fuzzinessedit for allowed settings.

* ```fuzzy_prefix_length```: Set the prefix length for fuzzy queries. Default is ```0```.

* ```phrase_slop```: Sets the default slop for phrases. If zero, then exact phrase matches are required. Default value is ```0```.

* ```boost```: Sets the boost value of the query. Defaults to ```1.0```.

* ```auto_generate_phrase_queries```: Defaults to ```false```.

* ```analyze_wildcard```: By default, wildcards terms in a query string are not analyzed. By setting this value to ```true```, a best effort will be made to analyze those as well.

* ```max_determinized_states```: Limit on how many automaton states regexp queries are allowed to create. This protects against too-difficult (e.g. exponentially hard) regexps. Defaults to 10000.

* ```minimum_should_match```: A value controlling how many "should" clauses in the resulting boolean query should match. It can be an absolute value (```2```), a percentage (```30%```) or a combination of both.

* ```lenient```: If set to ```true``` will cause format based failures (like providing text to a numeric field) to be ignored.

* ```time_zone```: Time Zone to be applied to any range query related to dates. See also JODA timezone.

* ```quote_field_suffix```: A suffix to append to fields for quoted parts of the query string. This allows to use a field that has a different analysis chain for exact matching. Look here for a comprehensive example.

* ```all_fields```: [6.0.0] Deprecated in 6.0.0. set default_field to * instead Perform the query on all fields detected in the mapping that can be queried. Will be used by default when the _all field is disabled and no default_field is specified (either in the index settings or in the request body) and no fields are specified.

When a multi term query is being generated, one can control how it gets rewritten using the rewrite parameter.

### Default Field

When not explicitly specifying the field to search on in the query string syntax, the ```index.query.default_field``` will be used to derive which field to search on. If the ```index.query.default_field``` is not specified, the ```query_string``` will automatically attempt to determine the existing fields in the index’s mapping that are queryable, and perform the search on those fields. Note that this will not include nested documents, use a nested query to search those documents.

### Multi Field

The ```query_string``` query can also run against multiple fields. Fields can be provided via the ```"fields"``` parameter (example below).

The idea of running the ```query_string``` query against multiple fields is to expand each query term to an OR clause like this:

```scala
field1:query_term OR field2:query_term | ...
```

For example, the following query:

```scala
GET /_search
{
    "query": {
        "query_string" : {
            "fields" : ["content", "name"],
            "query" : "this AND that"
        }
    }
}
```

matches the same words as

```scala
GET /_search
{
    "query": {
        "query_string": {
            "query": "(content:this OR name:this) AND (content:that OR name:that)"
        }
    }
}
```

Since several queries are generated from the individual search terms, combining them is automatically done using a ```dis_max``` query with a tie_breaker. For example (the ```name``` is boosted by 5 using ```^5``` notation):

```scala
GET /_search
{
    "query": {
        "query_string" : {
            "fields" : ["content", "name^5"],
            "query" : "this AND that OR thus",
            "tie_breaker" : 0
        }
    }
}
```

Simple wildcard can also be used to search "within" specific inner elements of the document. For example, if we have a ```city``` object with several fields (or inner object with fields) in it, we can automatically search on all "city" fields:

```scala
GET /_search
{
    "query": {
        "query_string" : {
            "fields" : ["city.*"],
            "query" : "this AND that OR thus"
        }
    }
}
```
Another option is to provide the wildcard fields search in the query string itself (properly escaping the ```*``` sign), for example: ```city.\*:something```:

```scala
GET /_search
{
    "query": {
        "query_string" : {
            "query" : "city.\\*:(this AND that OR thus)"
        }
    }
}
```

**Note:** Since \ (backslash) is a special character in json strings, it needs to be escaped, hence the two backslashes in the above query_string.

When running the ```query_string``` query against multiple fields, the following additional parameters are allowed:

* ```type```: How the fields should be combined to build the text query. See types for a complete example. Defaults to ```best_fields```

* ```tie_breaker```: The disjunction max tie breaker for multi fields. Defaults to 0

The fields parameter can also include pattern based field names, allowing to automatically expand to the relevant fields (dynamically introduced fields included). For example:

```scala
GET /_search
{
    "query": {
        "query_string" : {
            "fields" : ["content", "name.*^5"],
            "query" : "this AND that OR thus"
        }
    }
}
```

### Query string syntax

The query string “mini-language” is used by the Query String Query and by the q query string parameter in the search API.

The query string is parsed into a series of terms and operators. A term can be a single word — ```quick``` or ```brown``` — or a phrase, surrounded by double quotes — ```"quick brown"``` — which searches for all the words in the phrase, in the same order.

Operators allow you to customize the search — the available options are explained below.

**Field names**

As mentioned in Query String Query, the ```default_field``` is searched for the search terms, but it is possible to specify other fields in the query syntax:

* where the ```status``` field contains ```active```

```scala
status:active
```

* where the ```title``` field contains ```quick``` or ```brown```. If you omit the OR operator the default operator will be used

```scala
title:(quick OR brown)
title:(quick brown)
```

* where the ```author``` field contains the exact phrase ```"john smith"```

```scala
author:"John Smith"
```

* where any of the fields ```book.title```, ```book.content``` or ```book.date``` contains ```quick``` or ```brown``` (note how we need to escape the ```*``` with a backslash):

```scala
book.\*:(quick brown)
```

* where the field ```title``` has any non-null value:

```scala
_exists_:title
```

**Wildcards**

Wildcard searches can be run on individual terms, using ```?``` to replace a single character, and ```*``` to replace zero or more characters:

```scala
qu?ck bro*
```

Be aware that wildcard queries can use an enormous amount of memory and perform very badly — just think how many terms need to be queried to match the query string ```"a* b* c*"```.


**Note:** Pure wildcards \* are rewritten to exists queries for efficiency. As a consequence, the wildcard "field:*" would match documents with an empty value like the following: ``` { "field": "" } ``` ... and would not match if the field is missing or set with an explicit null value like the following: ``` { "field": null } ```

**Note:** Allowing a wildcard at the beginning of a word (eg "*ing") is particularly heavy, because all terms in the index need to be examined, just in case they match. Leading wildcards can be disabled by setting allow_leading_wildcard to false.

Only parts of the analysis chain that operate at the character level are applied. So for instance, if the analyzer performs both lowercasing and stemming, only the lowercasing will be applied: it would be wrong to perform stemming on a word that is missing some of its letters.

By setting ```analyze_wildcard``` to true, queries that end with a ```*``` will be analyzed and a boolean query will be built out of the different tokens, by ensuring exact matches on the first N-1 tokens, and prefix match on the last token.

**Regular Expressions**

Regular expression patterns can be embedded in the query string by wrapping them in forward-slashes (```"/"```):

```scala
name:/joh?n(ath[oa]n)/
```

**Fuzziness**

We can search for terms that are similar to, but not exactly like our search terms, using the “fuzzy” operator:

```scala
quikc~ brwn~ foks~
```

This uses the Damerau-Levenshtein distance to find all terms with a maximum of two changes, where a change is the insertion, deletion or substitution of a single character, or transposition of two adjacent characters.

The default edit distance is ```2```, but an edit distance of ```1``` should be sufficient to catch 80% of all human misspellings. It can be specified as:

```scala
quikc~1
```

**Proximity Searches**

While a phrase query (eg ```"john smith"```) expects all of the terms in exactly the same order, a proximity query allows the specified words to be further apart or in a different order. In the same way that fuzzy queries can specify a maximum edit distance for characters in a word, a proximity search allows us to specify a maximum edit distance of words in a phrase:

```scala
"fox quick"~5
```

The closer the text in a field is to the original order specified in the query string, the more relevant that document is considered to be. When compared to the above example query, the phrase ```"quick fox"``` would be considered more relevant than ```"quick brown fox"```.

**Ranges**

Ranges can be specified for date, numeric or string fields. Inclusive ranges are specified with square brackets [```min TO max```] and exclusive ranges with curly brackets ```{min TO max}```.

* All days in 2012:

```scala
date:[2012-01-01 TO 2012-12-31]
```

* Numbers 1..5

```scala
count:[1 TO 5]
```

* Tags between alpha and omega, excluding alpha and omega:

```
tag:{alpha TO omega}
```

* Numbers from 10 upwards

```
count:[10 TO *]
```

* Dates before 2012

```
date:{* TO 2012-01-01}
```

Curly and square brackets can be combined:

* Numbers from 1 up to but not including 5

```
count:[1 TO 5}
```

Ranges with one side unbounded can use the following syntax:

```scala
age:>10
age:>=10
age:<10
age:<=10
```

To combine an upper and lower bound with the simplified syntax, you would need to join two clauses with an AND operator:

```scala
age:(>=10 AND <20)
age:(+>=10 +<20)
```

The parsing of ranges in query strings can be complex and error prone. It is much more reliable to use an explicit range query.

**Boosting**

Use the boost operator ```^``` to make one term more relevant than another. For instance, if we want to find all documents about foxes, but we are especially interested in quick foxes:

quick^2 fox
The default boost value is 1, but can be any positive floating point number. Boosts between 0 and 1 reduce relevance.

Boosts can also be applied to phrases or to groups:

"john smith"^2   (foo bar)^4