# MPSchema

A priority in designing the Schema class and validation interface is to minimize the differences from the Newtonsoft.Json.Schema interface, so that the new library can be a drop-in replacement with few changes needed.

~[](images/mpschema-uml.png)

## Subschema Representation

The subschema uses a compressed format because a subschema can potentially have a very large number of fields, which are almost always sparsely stored.

The subschema has two private fields:

1. A data field – which points to
   - an object, if the subschema has one keyword
   - an object array, if the subschema has more than one keyword
   - null if the object has no keywords
2. A flags field – which consists of
   - keyword bits – one for each of >30 keywords except "type"
   - type bits – one for each of the 7 types (array, boolean, int, null, number, object, string) 
   - remaining bits – will probably be used to store hashcode to support fast deduplication

The data field points to an array if there is more than one keyword.

The data for a particular keyword is in the element whose index is the same as the index of the keyword in a set of all the keywords in the subschema ordered by the keyword's bit value.

The index can be efficiently computed by masking away lower order bits (flags & b-1) using a hardware PopCount function in .NET Core 3 or by using well-known bit-hacking routines. (See http://graphics.stanford.edu/~seander/bithacks.html#CountBitsSetParallel) The lowest order bit can be efficiently searched for by computing flags & -flags and can be efficiently cleared with a choice of either flags -= flags & -flags  or flags &= flags-1. 

![](/images/subschema-uml.png)

Access to the data is handled by the functions:

- `object GetData(keyword)` - Accesses the data for the keyword
- `void SetData(keyword, object)` - Modifies the data for the keyword

Subschema contains about three dozen properties that provides typed property syntax, which wrap the calls to GetData and SetData:

```csharp
public double? Maximum
{
	get => (double?) GetData(SchemaKeywords.Maximum);
	set => SetData(SchemaKeywords.Maximum, value);
}
```

The **Compressed** bit (bit63) indicates whether the data is compressed into a compact array. If compressed, new keywords can't be added. If not, the subschema points to a large array, where the keyword's value is used as its data's position in the array. The 63rd bit was chosen because it is the sign bit and amd64 has dedicated instructions for testing negative numbers. The compressed bit is checked more frequently than any other bit; it is checked on each property access and therefore is optimized to be fast.

The last two keyword bits are interesting.

1. **Metadata** bit. Keywords that don't perform validations (typically, metadata keywords like `title`, `description`, `example`, id) as well as unknown keywords are stored in MetaData. The value for MetaData is a sorted KeyValuePair<string,object> array.
2. **CustomValidation** bit. This is a hook that points to a validation event handler to add additional custom validations in similar fashion to Newtonsoft.Json.Schema's custom validation.

The first bit, the **Valid** bit, is not a JSON Schema keyword. It is unused right now and will probably be removed. Its purpose was originally to support unit tests that read JSON files.


