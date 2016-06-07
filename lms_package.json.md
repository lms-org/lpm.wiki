#lms_package file
```
{
"name": "<packageName>",
"description":"awesome foo package",
"includes":["foo/include"]
"targets":["foo1,foo2"]
"installGlobal":"true/false"
}
```

* ```targets``` is optional, it only has to be set if the name is not the same as the CMake target-name or if there is more  
 than one target
* ```installGlobal``` by default false, it will ask the user to install the package globally, --local will suppress question #TODO