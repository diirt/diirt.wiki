The simplest way to learn how to write a formula function is to look at the implementation of the ones already provided in the [[formula package|https://github.com/diirt/diirt/tree/master/pvmanager/datasource-formula/src/main/java/org/diirt/datasource/formula]].

Each package (e.g. array, math, vnumber, ...) provides a set of function. Each function can be implemented as an inner class, a package private class or a public class. The function set must be a [[registered extension|Extensions]] using the ServiceLoader pattern. The [[pom.xml|https://github.com/diirt/diirt/blob/master/pvmanager/datasource-formula/pom.xml]] shows how.

## Types of functions

When implementing a function, one needs to choose the right class to implement. Refer to their respective javadocs for more details.

* **[[FormulaFunction|http://diirt.org/maven-site/apidocs/org/diirt/datasource/formula/FormulaFunction.html]]** - This is the base interface for all formula functions. This should be used for all pure functions (i.e. stateless). For examples, see [[EnumFromVNumberFunction|https://github.com/diirt/diirt/blob/master/pvmanager/datasource-formula/src/main/java/org/diirt/datasource/formula/venum/EnumFromVNumberFunction.java]], [[ConcatStringsFunction|https://github.com/diirt/diirt/blob/master/pvmanager/datasource-formula/src/main/java/org/diirt/datasource/formula/vstring/ConcatStringsFunction.java]] (uses var args), [[ConditionalOperatorFormulaFunction|https://github.com/diirt/diirt/blob/master/pvmanager/datasource-formula/src/main/java/org/diirt/datasource/formula/vnumber/ConditionalOperatorFormulaFunction.java]].

* **[[AbstractXxxToXxxFormulaFunction|http://diirt.org/maven-site/apidocs/org/diirt/datasource/formula/package-summary.html]]** - These classes can be extended for pure functions (stateless) that match the argument types and return types. They take care of details such as null values, alarms and timestamp. For examples, see [[MathFunctionSet|https://github.com/diirt/diirt/blob/master/pvmanager/datasource-formula/src/main/java/org/diirt/datasource/formula/math/MathFunctionSet.java]], [[VNumberFunctionSet|https://github.com/diirt/diirt/blob/master/pvmanager/datasource-formula/src/main/java/org/diirt/datasource/formula/vnumber/VNumberFunctionSet.java]].

* **[[StatefulFormulaFunction|http://diirt.org/maven-site/apidocs/org/diirt/datasource/formula/StatefulFormulaFunction.html]]** - This is the base class for all stateful functions, those where the return value is not determined just by the arguments. 

* **[[DynamicFormulaFunction|http://diirt.org/maven-site/apidocs/org/diirt/datasource/formula/DynamicFormulaFunction.html]]** - This is the base class for all functions that may dynamically connect and disconnect channels. 

When implementing a function, you should keep in mind null values, alarm conditions, timestamp, metadata and function cleanup for stateful formula
