Here's a space for outlining some draft coding / naming conventions for RcppSMC.

Indentation depth: 4 spaces. Braces K&R.

```//Macros and pre-processor definitions
#define ALL_CAPITALS

typedef double SomeType                      //camelcase initial capitals

class CamelCase {
    Type instanceOfType;                     //camelcase initial lower case
    Type* pCamelCase;                        //Pointers camelcase with a p prefix
    
    double doSomething();                    //camelcase initial lower case
    Type getSomethingOfType const(...);      //Getters have a get prefix
    const Type& getObjectRef const(...);     //Ref suffix for definiteness 
    void SetSomethingOfType(Type camelCase); //Setters a set
}

double myFunction(int number) {               //camelcase initial lower case
    if (condition) {                          //braces and indentation K&R, thus
        return 1.0;
    } else { 
        return double(number) / 7.0;
    }
}
```
Note at present the codebase is not consistent with these conventions, which are an aspiration rather than description of the current state (see [https://github.com/rcppsmc/rcppsmc/issues/39]).
