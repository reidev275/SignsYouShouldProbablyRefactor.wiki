#### Example
 ```csharp
switch (color)
{
  case "red": 
    ProcessRed();
    break;
  case "blue":
    ProcessBlue();
    break;
  default:
    throw new NotImplementedException(color);
}
 ```
#### Why is this bad? 
1. If we have already identified that code can change along a specific seam we should protect ourselves against future change along the seam to align with the Open/Closed principal.
2. If we want to handle a new color we have to add code to process the color and also remember to update the switch statement which violates DRY principals.
 
#### Resolved
```csharp
interface IColorHandler
{
  bool Process();
}

class DrawingApp
{
  readonly IEnumerable<IColorHandler> _colorHandlers;

  public DrawingApp(IEnumerable<IColorHandler> colorHandlers)
  {
    if (colorHandlers == null) throw new ArgumentNullException("colorHandlers");
    _colorHandlers = colorHandlers;
  }

  public void SetColor(string color)
  {
    foreach (var handler in _colorHandlers)
    {
      
    }
  }
}
```
