# MP.Json.Validation

## Introduction

MP.Json.Validation is a high-performance JSON Schema validation library for validating JSON documents against a schema. This library was built for our DataPlanning feature to support the real-time validation of a large number of event messages passing through our system each second.

It includes an extremely lightweight JSON document object and an equally lightweight JSON Schema object model. It supports JSON parsing and JSON Schema validation of JSON documents against JSON schemas.

We built this library because other JSON Schema validation libraries did not perform fast enough and/or simply consumed too much memory. This library has been able to perform validation 1 to 2 orders of magnitude faster than other packages such as Newtonsoft.Json.Schema and Manatee.Json. The memory footprint of each schema is also a tenth or more of Newtonsoft.Json.Schema.

MP.Json.Validation also conforms to the latest standards including Drafts 4, 6, 7 and 2019-09 of JsonSchema. It's been validated by industry-standard JSON and JSON Schema Test Suites.

## Command-Line Validator

`mpjson` (the `MP.Json.Cli` project) validates a JSON file or standard input against a schema and prints the errors as a JSON array. See [[Command-Line Validator|Command-Line-Validator]].
