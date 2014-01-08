#### Example
 ```csharp
interface IBaker
{
  void Bake();
}

class PizzaBaker : IBaker
{
  public void Bake()
  {
    ...
  }

  public void AddToppings()
  {
    ...
  }
}
 ```
#### Why is this bad? 
1. If we have any code that actually calls AddToppings we are probably breaking the Liskov Substitution Principal.
2. Code that calls the non interface method must be dealing with the concrete class rather than utilizing polymorphism.
 
#### Resolved
```csharp
interface IBaker
{
  void Bake();
}

interface IPizzaTopper
{
  void AddToppings();
}

class PizzaBaker : IBaker, IPizzaTopper
{
  public void Bake()
  {
    ...
  }

  public void AddToppings()
  {
    ...
  }
}
```
