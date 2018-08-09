# Generate Java Function Signature
* Compile Java side of the source
* Find the class file for Java class
* javap -p -s -v -cp ${your-class-file-path} Your-Java-Class
```
javap -p -s -v -cp ./build/intermediates/classes/debug/com/example/hellojnicallback JniHandler
```
