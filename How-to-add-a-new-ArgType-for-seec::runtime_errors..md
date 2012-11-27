## Add a new entry for your argument type in ArgumentTypes.def:

`SEEC_RUNERR_ARG(MyType)`

This will automatically add a value to the ArgType enum class, and include your argument type in any code that switches over the argument types.


## Create a class for arguments of your new type.

In ArgumentTypes.hpp, you must create a class for your argument type named ArgX, where X is the name of your argument type. This class must inherit from Arg. The Arg constructor must be passed an ArgType, which should be the type for your class. For example:

```C++
class ArgMyType : public Arg {
  // My data
public:
  ArgMyType()
  : Arg(ArgType::MyType)
  {}

  ArgMyType(ArgMyType const &) = default;

  virtual ~ArgMyType();

  // Serialize the argument data.
  virtual uint64_t data() const;

  // Deserialize from data.
  static std::unique_ptr<Arg> deserialize(uint64_t Data);

  // Support LLVM's dynamic casting.
  static bool classof(ArgMyType const *) { return true; }

  // Support LLVM's dynamic casting.
  static bool classof(Arg const *A) { return A->type() == ArgType::MyType; }
};
```


## Make your argument class usable with ICU formatting.

In UnicodeFormatter.cpp you must add an overload of formatArg() that receives a reference to a const object of your argument's class type, and returns an [ICU Formattable](http://www.icu-project.org/apiref/icu4c/classicu_1_1Formattable.html) object. For example:

```C++
Formattable formatArg(ArgMyType const &A) {
  return Formattable("MyType");
}
```