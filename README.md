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

# JAR

```
mkdir applib

cd ../

jar --create --file=mymodapp/applib/appfuncs.jar -C mymodapp/appmodules/appfuncs .

jar --create --file=mymodapp/applib/appstart.jar --main-class=appstart.mymodappdemo.MyModAppDemo -C mymodapp/appmodules/appstart .

jlink --launcher MyModApp=appstart --module-path mymodapp/applib --add-modules appstart --output mylinkedmodapp

java -p mymodapp/applib -m appstart
```