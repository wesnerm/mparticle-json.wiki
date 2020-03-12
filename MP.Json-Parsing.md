![](/images/json-parser-object.png)

JSON Parsing is performed using one of the following:

1. `MPJson.Parse(string/TextReader)` – parses the string/stream into MPJson or throws a FormatException
2. `MPJson.TryParse(string, TextReader, out MPJson)` – parses the data into MPJson or returns false. MPJson.Undefined.
3. `new JsonParser().Parse(TextReader)` – parses the data into MPJson or returns MPJson.Undefined.

JSON Parsing is fully conformant when JsonParser.Strict is true.

When strict mode is off, single quotes are available to delimit strings. This is useful for creating readable unit tests.

JsonParser.Parse returns an MPJson object. The object will be MPJson.Undefined, if a parsing failure occurs, in which case Line, Column, and Message will be populated with the parsing error details.