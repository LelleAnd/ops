# Release Notes #
The major changes for each release tag is noted below. For minor changes see the git log.

## tags 4.3.x-y ##
Requires the tinyxml2 library which 4.2.x-y doesn't.

### 4.3.7-0 ###
* Added possibility to add additional arguments to cmake calls
* Added private constructor to generated C++ 'only definition' classes
* C++: Added missing lock, that might have lead to assert() failures during shutdown
* C++: Changed params to const ref in ErrorService::report()
* C++: Changed return type on ReferenceHandler::size()
* Delphi: Added version defines (in cmake-generated file *uOps.Version.pas*), e.g.:
```
  const
    OPS_VERSION = '4.3.7';
    OPS_VERSION_MAJOR = 4;
    OPS_VERSION_MINOR = 3;
    OPS_VERSION_PATCH = 7;
    OPS_VERSION_NUMBER = 40307;
```

### 4.3.6-0 ###
* Updated published metadata for all languages to be in par with C++
* C++: Changed visibility of referenceHandler in class Reservable
* C++: Renamed Sender::create to Sender::createMCSender

### 4.3.5-0 ###
* Refactored C++ metadata handling
* Added [Shared Memory transport](OpsConfig.md#transport-mechanism-specifics) for C++ (from experimental-branch)
* OPSListener tool: Updated presentation of metadata

### 4.3.4-0 ###
* Added field validation to generated Ada and Delphi code. See [message validation](MessageValidation.md).
* Added OPS version defines for C++ (in cmake-generated file *OPSVersion.h*), e.g.:
```
	#define OPS_VERSION "4.3.4"
	#define OPS_VERSION_MAJOR 4
	#define OPS_VERSION_MINOR 3
	#define OPS_VERSION_PATCH 4
	#define OPS_VERSION_NUMBER 40304
```
* Updated to support newer versions of the C++ Boost library (tested with version 1.90). See also [prerequisites](Prerequisites.md).

### 4.3.3-0 ###
* Added compile-time construction of idl type-strings for C++17 and up
* Changed C++ SerializableFactory::create parameter type to string_view for C++17 and up
* Changed member initialization to direct-initialization in generated C++ code

### 4.3.2-3 ###
* Cleanup of C++ code (removed a lot of ifdef's for C++14 features)
* Corrected C++ Subscriber methods waitForNewData() used when polling for messages

### 4.3.2-2 ###
* Added missing string member initialization using compile directives in the idl-files. See [compile directive description](IDLLanguage.md#compile-directives) for directive "//@init = ...".

### 4.3.2-1 ###
* Added possibility to explicitly **initialize idl members** of OPS core types (incl. fixed sized arrays thereof), except type string, from compile directives in the idl-files. See [compile directive description](IDLLanguage.md#compile-directives) for directive "//@init = ...".
* Updated naming of some internal member variables in generated C++ and Delphi classes.

### 4.3.2-0 ###
* Changed generated C++ type for idl version from 'char' to 'uint8_t'.
* Changed generated C++ type for idl 'byte' from 'char' to 'uint8_t'. The old behaviour can be retained by adding argument *'-retain char'* to the **opsc** command when compiling idl's. See also the [opsc description](IDLCommandlineCompiler.md). 

### 4.3.1-1 ###
* Made C++ class *fixed_string* constexpr capable. Requires at least a **C++14** compiler.
* Updated naming of internal member variables in generated C++ classes.

### 4.3.1-0 ###
* Changed default C++ standard to **C++17**. The support for some older standards still exist but will in a near future be dropped.

### 4.3.0-5 ###
* Added **'in-process' transport for Ada**. See [Defining Topics and Configuration](OpsConfig.md).
* Added Ada test program UnitTestExample.

### 4.3.0-4 ###
* Added possibility to generate **'validation' code** from compile directives in the idl-files. See [message validation](MessageValidation.md).

### 4.3.0-3 ###
* Improved support for Delphi 10.x and older.

### 4.3.0-2 ###
* Minor fixes for jar-file installs on windows.
* Added C++ test program UnitTestExample.

### 4.3.0-1 ###
* Changed to require atleast **CMake version 3.10**.

### 4.3.0-0 ###
* Changed code to use the **tinyxml2 library** instead of an internal parser.


---
## tags 4.2.x-y ##
Last version that doesn't require the tinyxml2 library.

### 4.2.0-7 ###
* Added **'in-process' transport for C++**. See [Defining Topics and Configuration](OpsConfig.md).

### 4.2.0-6 ###
* Added TCP many-2-many transport to C# and Java.

### 4.2.0-5 ###
* Added TCP many-2-many transport to Python.
* Added possibility to use hostnames instead of IP-addresses.
