# Command-Line Validator (mpjson)

`MP.Json.Cli` is a console app that validates a JSON document against a JSON Schema and writes the validation errors to standard output as a JSON array. The executable is called `mpjson`.

## Usage

```
mpjson <schema.json> [data.json | -] [options]
```

The document is read from standard input when no data file is given or the data file is `-`.

| Option | Description |
|---|---|
| `-m`, `--max-errors <n>` | Stop after reporting `n` errors (default: all) |
| `-c`, `--coerce` | Allow strings to be coerced to numbers and booleans (`JsonValidator.CoerceStringsToValues`) |
| `-h`, `--help` | Show usage |

### Examples

```
mpjson schema.json event.json
cat event.json | mpjson schema.json
mpjson schema.json - --max-errors 1 < event.json
```

From the repository, without installing:

```
dotnet run --project MP.Json.Cli -- schema.json event.json
```

## Output

A valid document produces an empty array:

```json
[]
```

An invalid document produces one object per error:

```json
[
  { "errorType": "AdditionalProperties", "path": "#/data/custom_attributes/foo-not-defined", "schemaPath": "#/properties/data/properties/custom_attributes/additionalProperties", "value": "bar" },
  { "errorType": "Pattern", "path": "#/data/custom_attributes/foo-number", "schemaPath": "#/properties/data/properties/custom_attributes/properties/foo-number/$ref/pattern", "value": "123a", "expected": "^[0-9]*$" }
]
```

| Field | Description |
|---|---|
| `errorType` | The failing keyword, a value of `MP.Json.Validation.ErrorType` (e.g. `Required`, `Type`, `Pattern`, `Maximum`) |
| `path` | JSON Pointer to the failing location in the document |
| `schemaPath` | JSON Pointer to the failing keyword in the schema |
| `value` | The offending value, or a related value (for `Type` errors, the actual type name) |
| `expected` | What the schema expected (the pattern, limit, required property name, allowed types, ...). Omitted when the expectation is a subschema rather than a plain JSON value. |

## Exit codes

| Code | Meaning |
|---|---|
| 0 | Valid; `[]` was written |
| 1 | Invalid; the errors were written |
| 2 | Usage error, unreadable file, malformed JSON or an invalid schema. A message goes to standard error and nothing is written to standard output. |

## Notes

* The library gives each `pattern` regex a 100 ms match timeout. A match that exceeds it is reported as a `TimeLimit` error, which also cancels the rest of that validation. The timeout only affects that one match: the pattern keeps working for later documents. (Limits below ~16 ms are not used because .NET measures regex timeouts with a clock that advances in ~15.6 ms steps on Windows, so short limits fire on matches that take microseconds.)
* In a fresh process, the first regex match also pays the cost of JIT-compiling the .NET regex engine. The CLI runs one throwaway regex match before validating so that cost never counts against a real pattern's time budget.
* The validator logic lives in `MP.Json.Cli.ValidatorCommand.Run(args, stdin, stdout, stderr)`, which the tests in `MP.Json.Test/Cli.Test` call directly.
* The project is set up as a .NET tool (`PackAsTool`), so `dotnet pack MP.Json.Cli` produces a package that can be installed with `dotnet tool install`.
