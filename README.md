# Exports and requires

```
javac -d appmodules/appfuncs appsrc/appfuncs/appfuncs/simplefuncs/SimpleMathFuncs.java
```

```
javac -d appmodules/appfuncs appsrc/appfuncs/module-info.java
```

```
javac -d appmodules/appfuncs appsrc/appfuncs/module-info.java appsrc/appfuncs/appfuncs/simplefuncs/SimpleMathFuncs.java
```

```
javac --module-path appmodules -d appmodules/appstart appsrc/appstart/module-info.java appsrc/appstart/appstart/mymodappdemo/MyModAppDemo.java
```

```
java --module-path appmodules -m appstart/appstart.mymodappdemo.MyModAppDemo
```

# Exports to

```
javac -d appmodules --module-source-path appsrc appsrc/appstart/appstart/mymodappdemo/MyModAppDemo.java
```

```
java --module-path appmodules -m appstart/appstart.mymodappdemo.MyModAppDemo
```

# Requires transitive

```
javac -d appmodules --module-source-path appsrc appsrc/appstart/appstart/mymodappdemo/MyModAppDemo.java
```

```
java --module-path appmodules -m appstart/appstart.mymodappdemo.MyModAppDemo
```
