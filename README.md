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

# jlink

Use `JAVA_HOME` env variable

```
jlink --launcher MyModApp=appstart/appstart.mymodappdemo.MyModAppDemo --module-path "$JAVA_HOME"/jmods;mymodapp/appmodules --add-modules appstart --output mylinkedmodapp
```

In case if it is not set

```
jlink --launcher MyModApp=appstart/appstart.mymodappdemo.MyModAppDemo --module-path /usr/lib/jvm/java-17-openjdk-amd64/jmods;mymodapp/appmodules --add-modules appstart --output mylinkedmodapp
```

Or just try to remove first module

```
jlink --launcher MyModApp=appstart/appstart.mymodappdemo.MyModAppDemo --module-path mymodapp/appmodules --add-modules appstart --output mylinkedmodapp
```