## MPJson Object Model

![](/images/mpjson-uml.png)

MPJson is a lightweight struct wrapper over raw .NET objects. This is why it uses substantially less memory than Newtonsoft.Json and Manatee.Json.

To really appreciate how light this representation is, the representation of a string is a String object (with no object wrapper). The representation of an array is an Array (more specifically, object[] or assignable array like string[]). The representation of a number is a boxed Double. Boxed Boolean objects are used for boolean values, but those boxed values are typically shared and conveniently accessible through MPJson.True and MPJson.False.

This table details the internal representation of an MPJson object.

| Type     | Syntax           | Alternative Syntax | Internal Representation |
|----------|------------------|--------------------|-------------------------|
|Undefined | MPJson.Undefined |                    | DBNull.Value            |
|Null	   |MPJson.Null       | default(MPJson)    | (null)                  |
|Boolean   | MPJson.True <br>  MPJson.False  |new Json(bool) | Boolean object|
|Number	   |0	              |new Json(double)    | Double object           |
|String	   |"string"	      |new Json(string)	   | String object           |
|Array	   |MPJson.Array(1,2,3)|                   | object[]                |
|Object	   |MPJson.Object("a", 1, "a", 2)| MPJson.Object(MPJson.Property("a", 1), MPJson.Property("b", 2)) | sorted KeyValuePair<string, object>[] |

The default value for MPJson, `default(MPJson)`, is `MPJson.Null`: a JSON null is stored as `null`. Undefined means "no value" and is stored as `DBNull.Value`. It is never produced by parsing JSON text, but it is returned when a parse fails (`TryParse`) and when an indexer asks for a property or element that does not exist, so `json["a"].IsUndefined` tells a missing property apart from one whose value is `null`. `HasValue` is true for every value except undefined, including `MPJson.Null`.

Booleans, numbers, and strings have an implicit conversion to MPJson. (A null string converts to a MPJson.Null value).

MPJson.From takes a raw value and wraps it with an MPJson wrapper. MPJson.Value retrieves the raw value.

The purpose of the MPJson structure is to expose JSON accessor methods, formatting.

It also provides deep equality with Equals(also, operator==) and hashing operations with GetHashCode. ToString is overloaded to emit compact JSON.

# Object Representation and Performance

Objects are stored as KeyValuePair<string, object>[] arrays sorted by key. This representation was chosen because it uses a minimum amount of memory and the KeyValuePair type is the native representation of .NET Dictionaries. It is trivial to convert this to a Dictionary for constant-time lookup by passing the array to the constructor of a Dictionary.

Using a Dictionary as the native representation of a JSON object (as is done by ManateeJson and NewtonsoftJson) adds an overhead of about 300 bytes! 

The KeyValuePair array can do lookups with worst-case O( lg n ) comparisons. This is asymptotically inferior to a hashtable's expected O(1) behavior. However, object sizes are typically small and the KeyValuePair arrays have much lower overhead and better locality that compensate for this. Also, KVP arrays have better worst-case performance.

In addition, during schema validation, cross lookup of two property arrays is performed in O(m lg(n) / lg(m) ), where n and m are the sizes of the two arrays. When m is greater or equal to n, runtime is effectively and theoretically constant-time worst-case. Here's an example of this in Subschema.cs:

```csharp
    	    /// <summary>
        /// Fast approach to search all properties
        /// </summary>
        /// <typeparam name="T"></typeparam>
        /// <param name="instMap"></param>
        /// <param name="schemaMap"></param>
        /// <remarks> O(n lg(m/n)) where n is |schema properties| and m is |instance properties| </remarks>
        private void DivideAndConquer<T>(KeyValuePair<string, object>[] instMap, KeyValuePair<string, T>[] schemaMap)
            => DivideAndConquer(instMap, schemaMap, 0, instMap.Length - 1, 0, schemaMap.Length - 1);

        private void DivideAndConquer<T>(KeyValuePair<string, object>[] instMap, KeyValuePair<string, T>[] schemaMap,
            int istart, int iend,
            int sstart, int send)
        {
            while (sstart < send)
            {
                int mid = sstart + send >> 1;
                int partition = instMap.GetPropertyIndex(schemaMap[mid].Key, istart, iend);
                int istart2;
                if (partition >= 0)
                {
                    istart2 = partition + 1;
                }
                else
                {
                    partition = ~partition;
                    istart2 = partition;
                }

                DivideAndConquer(instMap, schemaMap, istart2, iend, mid + 1, send);
                iend = partition - 1;
                send = mid - 1;
            }
        }
```

