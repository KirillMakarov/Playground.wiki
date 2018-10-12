# Different scope for class

in library module

```
// we cannot use scope annotation because we want to use it in different scopes
class MyFeature @Inject constructor(/*...*/) {
}
```

In app/client module

Dagger
```
class Module {
  //...
  @Provides
  @MyScope
  fun provideFeature (/*deps*/) {
    return MyFeature(/*all deps*/) // on each changing dependency I should provide it here
  }
}
```

Toothpick:
```
//in scoped module
bindClass<MyFeature>(MyFeature::class).singletonInScope()
```

# Using bind on classes without interfaces if we want scope

in library module

```
// we cannot use scope annotation because we want to use it in different scopes
class MyFeature @Inject constructor(/*...*/) {
}
```

Dagger
```
    @MyScope
    @Binds
    abstract fun bindFeature(feature: MyFeature): MyFeature //Not compiled

```

Toothpick:
```
//in scoped module
bindClass<MyFeature>(MyFeature::class).singletonInScope()
```