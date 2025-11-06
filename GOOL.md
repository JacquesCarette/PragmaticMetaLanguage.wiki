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

GOOL's `inOutFunc` generates a function based on three lists of variables: one of inputs, one of outputs, and o ne of variables that are both inputs and outputs.
