ERROR1 : xx.o missing and no known rule to make it.
```
When: Using Android Studio compile c/cpp file, and then delete one or more.
Solution: delete dir of ".externalNativeBuild" and rebuild the project.
```
ERROR2 : xx.a (xx.o) uses VFP register arguments, output does not.
```
Reason: Android no longer supports "-mfloat-abi=hard".
Solution: While compiling c/cpp codes to library, replace "-mfloat-abi=hard" by "-mfloat-abi=softfp" for Android section.
```