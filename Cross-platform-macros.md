There are directives in Office for Mac that can be used to create cross platform macros:
```
#If MAC_OFFICE_VERSION >=15 Then
  ' We are running Mac 15+
#Else
  ' We are not running Mac 15+
#End If
````
```
#If Mac
  ' Place your Mac macro here
#Else
  ' Place your Windows macro here
#End If
```