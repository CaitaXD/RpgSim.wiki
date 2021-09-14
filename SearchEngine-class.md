Namespaces

```using System.Collections.Generic;
using System.Linq;
using TMPro;
using UnityEngine;
using UnityEngine.UI;
```
Variables
``` 
    public TMP_InputField inputField { get;private set; }
    List<string> _results = new List<string>();
    int _increment = 0;
```
Constructor, recives an input field and assgin it to the class variable

```    
    public SearchEngine(TMP_InputField inputField)
    {
        this.inputField = inputField;
    }
```
The search consist of a for loop with a string.Contains check between the content of the inputfield and a List of strings.
```
    public List<string> Search(List<string> Data)
    {  
        _results = new List<string>();
        for (int i = 0; i < Data.Count; i++)
        {
            if (Data[i].ToLower().Contains(inputField.text.ToLower()))
            {
                _results.Add(Data[i]);
            }
        }
        return _results;
    }
```

This method listens for keyboard input, in order to scroll the current search results dysplayed in the UI, it uses the
 _increment varaible to offset the index of the results
```
       public void RollResultsList(List<Text> Texts)
    {
        if (_results.Count > Texts.Count)
        {
            if (Input.GetKey(KeyCode.DownArrow))
            {
              _increment++;
              for (int i = 0; i < Texts.Count; i++)
              {
                if (i + _increment < _results.Count) 
                {
                  if (_results.Last() != Texts.Last().text)
                  {
                  Texts[i].text = _results[i + _increment];            
                  }
                }
                  else _increment--;
              }
            } 
            if (Input.GetKey(KeyCode.UpArrow))
            {
            _increment--;
            for (int i = 0; i < Texts.Count; i++)
              {
                if (i + _increment >= 0) 
                {
                   if (_results[i] != Texts[i].text)
                   {
                    Texts[i].text = _results[i + _increment];
                   }
                }
                else _increment = 0;
              }  
            }
        }
    }
```


