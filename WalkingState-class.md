Namespaces
```
using System;
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
```

Class Varibles
```
    float lerpingFloat = -1;  
    Vector3 initPos;
    Vector3 destination = Vector3.positiveInfinity;
    int walkingSpeed;
    string attribute = "Speed";
```
This Class uses the FiniteStateMachine pattern.

WalkingState is child of the State class.

The consctructor recives the entetieScript of the entetie in wich it is instantiated.
```
    public WalkingState(EntetieScript entetieScript) : base(entetieScript)
    {
    }
```
This function recives a string witch is used as the Key for the fields dictionary from the Entetie class instantiated in the entetieScript.

It then gets the value to then be parsed on to a integer.

Obs: Only call this function for fields were the field value related to the atrribute contains numerals.

Obs2: Multiple values in side the same field is curently not supported so the function splits the string into an array and parses the first substring.
```
 private int GetAtrtibuteValue(string attribute)
    {
        string speedField = entetieScript.Entetie.fields[attribute];
        List<char> numbers = new List<char> { '1', '2', '3', '4', '5', '6', '7', '8', '9', '0' };
        int number = 0;
        string str = "";
        string[] speeds = speedField.Split(new string[] { "," }, System.StringSplitOptions.RemoveEmptyEntries);
        for (int i = 0; i < speeds[0].Length; i++)
        {
            if (numbers.Contains(speeds[0][i]))
            {
                str = str + speeds[0][i];
            }
        }
        number = int.Parse(str);
        return number;
    }
```
Start subrutine overrides the Start in the parent class.

This subroutine is called upon instantiation and does the follwing:
*   Gets a atribute value,then calls the method to extract the corresponding integer.
*   Initializes the KeyBinds Dictionary of the parent class and adds the Escape KeyCode, wich exits the WlaskingState.
*   Stores the initialPosition of the entetie.
*   Sets a flag that that indicates that the mouse is busy.
*   Hightlists the surrounding grid were the entetie can move.
```
    public override IEnumerator Start()
    {
        walkingSpeed = GetAtrtibuteValue(attribute) /5;
        KeyBinds = new Dictionary<KeyCode, Action>()
        {
            { 
                KeyCode.Escape,  delegate
                {
                    entetieScript.HighLightGridCircle(initPos, walkingSpeed, Color.white);
                    SelectionScript.SetNextEntetieToFirstIndex(entetieScript);
                    CancelMovement(initPos);
                    SelectionScript.HandleNextMove();
                }
            }
        };
        EntetieSearchUI.isPointerDraggin = true;
        initPos = entetieScript.transform.position;
        entetieScript.HighLightGridCircle(initPos, walkingSpeed, Color.green);
        yield break;
    }
```
Update function from Unity, overrides the Update in the parent class.
The Update:
* Handles the user inputs
* Sets the current Destination and moves the entetie there
```
    public override void Update()
    {       
        HanldeInput();
        SetDestination(walkingSpeed, initPos);
        WalkToDestination();
    }
```
This function move the entetie by lerping its position to the destination.

It then calls the SelectionScrit static method responsible for getting the next selected entetie to the moving state.
```
    private void WalkToDestination()
    {
        if (lerpingFloat > 0)
        {
            lerpingFloat += Time.deltaTime * 1.25f;
            entetieScript.transform.position = Vector3.Lerp(initPos, destination, lerpingFloat);
            if (Vector3.Distance(entetieScript.transform.position, destination) == 0)
            {
                Place();
                SelectionScript.HandleNextMove();
                return;
            }
        }
    }

```
This function Raycast from the mouse when the leftbutton is pressed if it collides with a valid destination cell it stores it in the destination class variable.

It then calls the selectionScript static method responsible for updating the order of the selected enteties.

```
    private void SetDestination(int WalkingSpeed, Vector3 initPos)
    {
        Commands.ClearDropDownMenus();
        entetieScript.gameObject.layer = 2;
        EntetieSearchUI.isPointerDraggin = true;
        RaycastHit hit;
        Ray ray = Camera.main.ScreenPointToRay(Input.mousePosition);
        List<GameObject> AvaliableSquares = new List<GameObject>();
        if (Physics.Raycast(ray, out hit))
        {
            if (Input.GetMouseButton(0))
            {  
                destination = hit.transform.position;               
                entetieScript.HighLightGridCircle(initPos, WalkingSpeed, Color.white);
                var dis = Vector3.Distance(initPos, hit.transform.position) / entetieScript.Testing.spacing;
                if (dis <= WalkingSpeed + entetieScript.Testing.grid.roundingErrorOffset && hit.transform.name == "Tile")
                {
                    lerpingFloat = 0.125f;
                    SelectionScript.SetNextEntetieToFirstIndex(entetieScript);
                }
                else CancelMovement(initPos);
            }
        }
    }
```
The Following methods are resopinsible for exiting the WalkingState, the CancelMovement gets the entetie back to its initial posisiton before exiting,
while the Place only exits the state
```
    protected override void CancelMovement(Vector3 initPos)
    {
        entetieScript.gameObject.layer = 0;
        entetieScript.transform.position = initPos;
        entetieScript.SetState(new IdleState(entetieScript));
    }
    protected override void Place()
    {
        entetieScript.gameObject.layer = 0;
        entetieScript.SetState(new IdleState(entetieScript));
    }
```

