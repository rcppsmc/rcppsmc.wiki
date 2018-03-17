This pages outlines suggested draft coding / naming conventions for RcppSMC:
- Indentation depth: 4 spaces. 
- Braces K&R.

```C++
#define ALL_CAPITALS

typedef double Type;                         //camelcase initial capitals

class CamelCase {                            //camelcase initial capitals
    Type instanceOfType;                     //camelcase initial lower case
    Type* pCamelCase;                        //Pointers camelcase with a p prefix
    
    double doSomething();                    //camelcase initial lower case
    Type getSomethingOfType const(...);      //Getters have a get prefix
    const Type& getObjectRef const(...);     //Ref suffix for definiteness 
    void setSomethingOfType(Type camelCase); //Setters a set prefix
};

double myFunction(int number) {               //camelcase initial lower case
    if (condition) {                          //braces and indentation K&R, thus
        return 1.0;
    } else { 
        return static_cast<double>(number) / 7.0;
    }
}
```
Note at present the codebase is not consistent with these conventions, which are an aspiration rather than description of the current state; see discussion at [issue #39](https://github.com/rcppsmc/rcppsmc/issues/39). New code should be written according to these standards insofar as is possible; old code should (eventually) be refactored to be consistent with them in the fullness of time.
