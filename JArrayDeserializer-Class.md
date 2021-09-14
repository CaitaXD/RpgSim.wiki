Namespaces

```
using Newtonsoft.Json.Linq;
using System.Collections.Generic;
using System.IO;
using System.Linq;
using System.Text;
```

Since i wanted a way to import data from wildly difrent enteties and have it show up in a single search call i decided to import it from json and stored in to a list wich contains a dictionary<string, string> were the Key is the name of some field and the value is the value of said field. 

The intended execution will occour, when reading a json file with the following pattern

```
[
  {
    "name": "SomeName",
    "Somefield": "SomeValue",
     ...
  },
  {
    "name": "SomeName",
    "Somefield": "SomeValue",
     ...
  },
  ...
 ]
```
Obs: It is essential to have a field "name" in each item, else the search algoritm will return an Exeption.

Obs2: Fields should not be repeated, for a dictionary should not have repeated keys, repeated items should be fine since they are stored on a List.

The parsing happens in the function below

```
    public static List<Dictionary<string,string>> JsonToStringStringDictionaryList (string path)
    {
        List<string> Results = new List<string>();
        var txtString = File.ReadAllText(path);
        JArray jArray = JArray.Parse(txtString);
        List<string> recipient;
        List<Dictionary<string, string>> fields = new List<Dictionary<string, string>>();

        for (int i1 = 0; i1 < jArray.Count; i1++)
        {
            JToken token = jArray[i1];
            string s = token.ToString();
            if (s.Contains("\""))
            { 
                Results = s.Split(new string[] { "\"," }, System.StringSplitOptions.RemoveEmptyEntries).ToList();
                fields.Add(new Dictionary<string, string>());
                for (int i = 0; i < Results.Count; i++)
                {
                    string var = Results[i];
                    recipient = var.Split(new string[] { "\":" }, System.StringSplitOptions.RemoveEmptyEntries).ToList();
                    fields[i1].Add(RemoveUnwantedCharacters(recipient[0]).Trim(), RemoveUnwantedCharacters(recipient[1]));
                }
            }
        }
        return fields;
    }
```
Thre is the need to clear special characters, albeit not all.

Thus the following function rebuilds the string with only the desired characters
```
    public static string RemoveUnwantedCharacters(this string str)
    {
        StringBuilder sb = new StringBuilder();
        foreach (char c in str)
        {
            if ((c >= '0' && c <= '9') || (c >= 'A' && c <= 'Z') || (c >= 'a' && c <= 'z') || c == '.' || c == '_' || c == '(' || c == ')')
            {
                sb.Append(c);
            }
        }
        return sb.ToString();
    }

```