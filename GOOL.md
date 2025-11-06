[GOOL](https://arxiv.org/pdf/1911.11824) is a Generic Object-Oriented Language.  GOOL is an example of an over language for the following under languages: Python, Java, C#, and C++.

Examples that stand out for GOOL, taken from a [PEPM paper](https://github.com/JacquesCarette/Drasil/blob/main/Papers/GOOL/GOOL.pdf), an [arXiv paper](https://arxiv.org/pdf/1911.11824) and [MacLachlan2020](https://macsphere.mcmaster.ca/bitstream/11375/25542/2/maclachlan_brooks_2020july_masc.pdf), are as follows:

# List Slice

List slicing is done in GOOL using `listSlice` using five arguments: the variable to assign the sliced list to, the list to slice, the starting index value, the ending index value, and the value of the step size.  The start, end and step size values are wrapped in Haskell's `Maybe` monad and default to the start of the list, the end of the list, and a step size of one, if `Nothing` is passed.

Here is an example to take the elements from indices `1` and `2` of `vs` and assign them to a new list (`someVs`):

```
listSlice someVs (valueOf vs) (Just $ litInt 1) (Just $ litInt 3) Nothing
```
The generated Python code is:
```
someVs = vs[1:3:]
```
The generated Java code is:
```
ArrayList<Double> temp = new ArrayList<Double>(0);
for (int i_temp = 1; i_temp < 3; i_temp++) {
   temp.add(vs.get(i_temp));
}
someVs = temp;
```

# Printing

In GOOL the print function can be used on lists.  The GOOL code for printing the list `vs` is `printLn vs`.

The generated Python code is:
```
print(vs)
```
The generated C++ code is:
```
std::cout << "[";
for (int list_i1 = 0; list_i1 < (int)(vs.size()) - 1; list_i1++) {
   std::cout << vs.at(list_i1);
   std::cout << ", ";
}
if ((int)(vs.size()) > 0) {
   std::cout << vs.at((int)(vs.size()) - 1);
}
std::cout << "]" << std::endl;
```

# Procedures with input, output and input-output parameters

GOOL's `inOutFunc` generates a function based on three lists of variables: one of inputs, one of outputs, and one of variables that are both inputs and outputs.  The `inOutFunc` also has arguments for the function name, scope, binding type (static or dynamic).

As an example, consider a function applyDiscount that takes a price and a discount, subtracts the discount from the price, and returns both the new price and a Boolean for whether the price is below 20. The discount is an input, the Boolean is an output and the price is both an input and an output.  In GOOL this is written using the `inOutFunc`, assuming variables `price`, `discount`, and `isAffordable` have been defined:

```
inOutFunc "applyDiscount" public static_ [discount] [isAffordable] [price]
   (bodyStatements [
     price &-= valueOf discount,
     isAffordable &= valueOf price ?< litFloat 20.0])
```
The generated Python code is:
```
def applyDiscount(price, discount):
   price = price - discount
   isAffordable = price < 20

   return price, isAffordable 
```
The generated Java code is:
```
public static Object[] applyDiscount(int price, int discount) {
   boolean isAffordable;
   price = price - discount;
   isAffordable = price < 20;
   Object[] outputs = new Object[2];
   outputs[0] = price;
   outputs[1] = isAffordable;
   return outputs;
}
```
The generated C# code is:
```
void applyDiscount(int &price, int discount, bool &isAffordable) {
   price = price - discount;
   isAffordable = price < 20;
}
```

# Design Patterns 

GOOL supports three design patterns as described below.  The description is copied from [MacLachlan2020](https://macsphere.mcmaster.ca/bitstream/11375/25542/2/maclachlan_brooks_2020july_masc.pdf), page 189.

## Strategy

`runStrategy` takes the name of the strategy to use, a list of pairs of strategy names and bodies, and `Maybe` a variable and value to assign after running the strategy.

## Observer

`initObserverList` can be passed a list of values and will generate a declaration of an observer list variable initially containing the given values. `addObserver` can then be used to add a given value to the observer list, and `notifyObservers` will call a method on each of the observers. 

## State

`initState` will take a name and a state label and generate a declaration of a variable with the given name and assign it the given state. The states are just literal strings. `changeState` takes the variable name and a new state, and changes the state of that variable to the new state. `checkState` takes the name of the state variable, a list of value-body pairs, and a fallback body, and generates a conditional (usually a switch statement) that checks the state and runs the corresponding body, or the fallback body if none of the states match.