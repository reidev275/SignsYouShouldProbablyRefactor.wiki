#### Example
 ```csharp
class LightSwitch
{
  public void TurnOn() { ... }
  public void TurnOff() { ... }
}

class DimmerSwitch : LightSwitch
{
  public int Lighten() { ... }
  public int Darken() { ... }
}
 ```
#### Why is this bad? 
1. If within the DimmerSwitch class a call is made to a base class method the location of the method is not apparent.  (Drastically intensified by multiple levels of inheritance)
2. Any change to LightSwitch also changes DimmerSwitch.  This breaks the Open Closed Principal because a change to one class has a direct impact on another class.
 
#### Resolved
By using the decorator pattern we are able to encapsulate all switch logic behind the ISwitch interface which affords us code reuse and follows DRY principals while still decoupling DimmerSwitch from a base class.
```csharp

interface ISwitch
{
  void TurnOn();
  void TurnOff();
}

class DimmerSwitch : ISwitch
{
  readonly ISwitch _switch;
  public DimmerSwitch(ISwitch switch)
  {
    if (switch == null) throw new ArgumentNullException("switch");
    _switch = switch;
  }
  public int Lighten() { ... }
  public int Darken() { ... }
  public void TurnOn()
  {
    _switch.TurnOn();
  }
  public void TurnOff()
  {
    _switch.TurnOff();
  }
}
```
