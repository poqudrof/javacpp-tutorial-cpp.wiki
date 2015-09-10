Welcome to the javacpp-tutorial-cpp wiki!


Error related to C++11

``` 
 /usr/include/c++/5.2.0/bits/c++0x_warning.h:32:2: error: 
#error This file requires compiler and library support for the ISO C++ 2011 standard. 
This support is currently experimental, and must be enabled with the -std=c++11 or -std=gnu++11 compiler options.
 #error This file requires compiler and library support for the \
```

Solution: 

In the Pom.xml file, you should tell to JavaCPP to compile with the option `-std=c++11`

``` xml 
 <plugin>
        <groupId>org.bytedeco</groupId>
        <artifactId>javacpp</artifactId>
        <version>1.0</version>    
        <configuration>
          <compilerOptions>
            <compilerOption>-std=c++11</compilerOption>
          </compilerOptions>
        </configuration>
      </plugin>
```

