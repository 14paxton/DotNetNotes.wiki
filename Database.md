# Create Unique Ids
[library](https://github.com/RobThree/IdGen)
[generators](https://github.com/pbolduc/FlakeGen/tree/master/src/FlakeGen)

---
> GUID is 128 bit (16 bytes) data. To convert GUID to integer without data loss, we cannot use Int32 or Int64.

> .NET 4.0 introduced BigInteger struct which is 128 bit integer. And GUID can be easily converted to BigInteger as follows.
```csharp
using System;
using System.Numerics;
 
class Program
{
    static void Main(string[] args)
    {
        // ex: 8a847645-8cac-422c-962a-fdf3aa220065            
        Guid g = Guid.NewGuid();
 
        // Convert GUID to BigInteger
        // ex: 134252730720501571475137903438348973637
        BigInteger bigInt = new BigInteger(g.ToByteArray());                       
    }
}
```
---

```csharp
Guid = Guid.NewGuid()
```

---

```csharp
var id64Generator = new Id64Generator();

public string generateID(string sourceUrl)
{
    return string.Format("{0}_{1}", sourceUrl, id64Generator.GenerateId());
}

// node 0
var id64Generator = new Id64Generator(0);

// node 1
var id64Generator = new Id64Generator(1);

// ... node 10
var id64Generator = new Id64Generator(10);
```

---

```csharp
internal static class CorrelationIdGenerator
{
    // Base32 encoding - in ascii sort order for easy text based sorting
    private static readonly char[] s_encode32Chars = "0123456789ABCDEFGHIJKLMNOPQRSTUV".ToCharArray();

    // Seed the _lastConnectionId for this application instance with
    // the number of 100-nanosecond intervals that have elapsed since 12:00:00 midnight, January 1, 0001
    // for a roughly increasing _lastId over restarts
    private static long _lastId = DateTime.UtcNow.Ticks;

    public static string GetNextId() => GenerateId(Interlocked.Increment(ref _lastId));

    private static string GenerateId(long id)
    {
        return string.Create(13, id, (buffer, value) =>
        {
            char[] encode32Chars = s_encode32Chars;

            buffer[12] = encode32Chars[value & 31];
            buffer[11] = encode32Chars[(value >> 5) & 31];
            buffer[10] = encode32Chars[(value >> 10) & 31];
            buffer[9] = encode32Chars[(value >> 15) & 31];
            buffer[8] = encode32Chars[(value >> 20) & 31];
            buffer[7] = encode32Chars[(value >> 25) & 31];
            buffer[6] = encode32Chars[(value >> 30) & 31];
            buffer[5] = encode32Chars[(value >> 35) & 31];
            buffer[4] = encode32Chars[(value >> 40) & 31];
            buffer[3] = encode32Chars[(value >> 45) & 31];
            buffer[2] = encode32Chars[(value >> 50) & 31];
            buffer[1] = encode32Chars[(value >> 55) & 31];
            buffer[0] = encode32Chars[(value >> 60) & 31];
        });
    }
}
```
---

# Type Comparisons
<table cellspacing="1" cellpadding="7" width="548" border="1">
<tbody>
<tr>
<td width="34%" style="border:1px solid #e1e2e2; padding:5px"><b>
</b><p align="center"><b>.NET Framework Type</b></p>
</td>
<td width="35%" style="border:1px solid #e1e2e2; padding:5px"><b>
</b><p align="center"><b>ADO.NET Database Type</b></p>
</td>
<td width="31%" style="border:1px solid #e1e2e2; padding:5px"><b>
</b><p align="center"><b>SQL Data Type</b></p>
</td>
</tr>
<tr>
<td width="34%" style="border:1px solid #e1e2e2; padding:5px">
<p>String</p>
</td>
<td width="35%" style="border:1px solid #e1e2e2; padding:5px">
<p>Varchar </p>
</td>
<td width="31%" style="border:1px solid #e1e2e2; padding:5px">
<p>Varchar()</p>
</td>
</tr>
<tr>
<td width="34%" style="border:1px solid #e1e2e2; padding:5px">
<p>String</p>
</td>
<td width="35%" style="border:1px solid #e1e2e2; padding:5px">
<p>Nvarchar</p>
</td>
<td width="31%" style="border:1px solid #e1e2e2; padding:5px">
<p>Nvarchar()</p>
</td>
</tr>
<tr>
<td width="34%" style="border:1px solid #e1e2e2; padding:5px">
<p>String</p>
</td>
<td width="35%" style="border:1px solid #e1e2e2; padding:5px">
<p>NChar</p>
</td>
<td width="31%" style="border:1px solid #e1e2e2; padding:5px">
<p>Nchar()</p>
</td>
</tr>
<tr>
<td width="34%" style="border:1px solid #e1e2e2; padding:5px">
<p>String</p>
</td>
<td width="35%" style="border:1px solid #e1e2e2; padding:5px">
<p>NText</p>
</td>
<td width="31%" style="border:1px solid #e1e2e2; padding:5px">
<p>NText</p>
</td>
</tr>
<tr>
<td width="34%" style="border:1px solid #e1e2e2; padding:5px">
<p>String</p>
</td>
<td width="35%" style="border:1px solid #e1e2e2; padding:5px">
<p>Text</p>
</td>
<td width="31%" style="border:1px solid #e1e2e2; padding:5px">
<p>Text</p>
</td>
</tr>
<tr>
<td width="34%" style="border:1px solid #e1e2e2; padding:5px">
<p>Double</p>
</td>
<td width="35%" style="border:1px solid #e1e2e2; padding:5px">
<p>BigInt</p>
</td>
<td width="31%" style="border:1px solid #e1e2e2; padding:5px">
<p>Float</p>
</td>
</tr>
<tr>
<td width="34%" style="border:1px solid #e1e2e2; padding:5px">
<p>DateTime</p>
</td>
<td width="35%" style="border:1px solid #e1e2e2; padding:5px">
<p>DateTime</p>
</td>
<td width="31%" style="border:1px solid #e1e2e2; padding:5px">
<p>Datetime</p>
</td>
</tr>
<tr>
<td width="34%" style="border:1px solid #e1e2e2; padding:5px">
<p>DateTime</p>
</td>
<td width="35%" style="border:1px solid #e1e2e2; padding:5px">
<p>SmallDateTime</p>
</td>
<td width="31%" style="border:1px solid #e1e2e2; padding:5px">
<p>Smalldatetime</p>
</td>
</tr>
<tr>
<td width="34%" style="border:1px solid #e1e2e2; padding:5px">
<p>Int</p>
</td>
<td width="35%" style="border:1px solid #e1e2e2; padding:5px">
<p>Int</p>
</td>
<td width="31%" style="border:1px solid #e1e2e2; padding:5px">
<p>Int</p>
</td>
</tr>
<tr>
<td width="34%" style="border:1px solid #e1e2e2; padding:5px">
<p>Int64</p>
</td>
<td width="35%" style="border:1px solid #e1e2e2; padding:5px">
<p>BigInt</p>
</td>
<td width="31%" style="border:1px solid #e1e2e2; padding:5px">
<p>Bigint</p>
</td>
</tr>
<tr>
<td width="34%" style="border:1px solid #e1e2e2; padding:5px">
<p>Int16</p>
</td>
<td width="35%" style="border:1px solid #e1e2e2; padding:5px">
<p>SmallInt</p>
</td>
<td width="31%" style="border:1px solid #e1e2e2; padding:5px">
<p>smallint</p>
</td>
</tr>
<tr>
<td width="34%" style="border:1px solid #e1e2e2; padding:5px">
<p>Byte[]</p>
</td>
<td width="35%" style="border:1px solid #e1e2e2; padding:5px">
<p>Binary</p>
</td>
<td width="31%" style="border:1px solid #e1e2e2; padding:5px">
<p>Binary()</p>
</td>
</tr>
<tr>
<td width="34%" style="border:1px solid #e1e2e2; padding:5px">
<p>Byte[]</p>
</td>
<td width="35%" style="border:1px solid #e1e2e2; padding:5px">
<p>Image</p>
</td>
<td width="31%" style="border:1px solid #e1e2e2; padding:5px">
<p>Image</p>
</td>
</tr>
<tr>
<td width="34%" style="border:1px solid #e1e2e2; padding:5px">
<p>Byte[]</p>
</td>
<td width="35%" style="border:1px solid #e1e2e2; padding:5px">
<p>VarBinary</p>
</td>
<td width="31%" style="border:1px solid #e1e2e2; padding:5px">
<p>Varbinary()</p>
</td>
</tr>
<tr>
<td width="34%" style="border:1px solid #e1e2e2; padding:5px">
<p>Byte</p>
</td>
<td width="35%" style="border:1px solid #e1e2e2; padding:5px">
<p>TinyInt</p>
</td>
<td width="31%" style="border:1px solid #e1e2e2; padding:5px">
<p>Tinyint</p>
</td>
</tr>
<tr>
<td width="34%" style="border:1px solid #e1e2e2; padding:5px">
<p>Bool</p>
</td>
<td width="35%" style="border:1px solid #e1e2e2; padding:5px">
<p>Bit</p>
</td>
<td width="31%" style="border:1px solid #e1e2e2; padding:5px">
<p>Bit</p>
</td>
</tr>
<tr>
<td width="34%" style="border:1px solid #e1e2e2; padding:5px">
<p>Decimal</p>
</td>
<td width="35%" style="border:1px solid #e1e2e2; padding:5px">
<p>Decimal</p>
</td>
<td width="31%" style="border:1px solid #e1e2e2; padding:5px">
<p>Decimal</p>
</td>
</tr>
<tr>
<td width="34%" style="border:1px solid #e1e2e2; padding:5px">
<p>Decimal</p>
</td>
<td width="35%" style="border:1px solid #e1e2e2; padding:5px">
<p>Money</p>
</td>
<td width="31%" style="border:1px solid #e1e2e2; padding:5px">
<p>Money</p>
</td>
</tr>
<tr>
<td width="34%" style="border:1px solid #e1e2e2; padding:5px">
<p>Decimal</p>
</td>
<td width="35%" style="border:1px solid #e1e2e2; padding:5px">
<p>SmallMoney</p>
</td>
<td width="31%" style="border:1px solid #e1e2e2; padding:5px">
<p>SmallMoney</p>
</td>
</tr>
<tr>
<td width="34%" style="border:1px solid #e1e2e2; padding:5px">
<p>Float</p>
</td>
<td width="35%" style="border:1px solid #e1e2e2; padding:5px">
<p>Float</p>
</td>
<td width="31%" style="border:1px solid #e1e2e2; padding:5px">
<p>Float</p>
</td>
</tr>
<tr>
<td width="34%" style="border:1px solid #e1e2e2; padding:5px">
<p>Guid</p>
</td>
<td width="35%" style="border:1px solid #e1e2e2; padding:5px">
<p>UniqueIdentifier</p>
</td>
<td width="31%" style="border:1px solid #e1e2e2; padding:5px">
<p>Uniqueidentifier</p>
</td>
</tr>
<tr>
<td width="34%" style="border:1px solid #e1e2e2; padding:5px">
<p>Real</p>
</td>
<td width="35%" style="border:1px solid #e1e2e2; padding:5px">
<p>Real</p>
</td>
<td width="31%" style="border:1px solid #e1e2e2; padding:5px">
<p>Real</p>
</td>
</tr>
</tbody>
</table>
