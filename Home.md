This is an implementation of messaging design pattern that allows zero-overhead message passing between modules. Each messaging system is made up of an instance of messenger, a set of module instances, and a set of messages.

# Usage
## Messenger
The messenger handles the message passing to and between modules. Each messaging system should have exactly one messenger. Messenger types is a generic type that should be specialized using the types of modules. The messenger handles the instantiation of each module and calls the default constructor for each module. Messenger is defined in _messenger.inl_ file. The following example demonstrates an example of messenger type specialization.
```cpp
#pragma once

// The definition of Messenger::Messenger
#include "messenger.inl"
// The definition of Test::ModuleA
#include "test-module-a.inl"
// The definition of Test::ModuleB
#include "test-module-b.inl"

namespace Test
{
	// The specialization of Messenger for our use with proper modules.
	typedef Messenger::Messenger<Test::ModuleA, Test::ModuleB> TestMessenger;
}
```
The following example demonstrates the instantiation of a messenger and the process of passing a message to messenger. It also demonstrates an access to module. The access to a module is done via the index of the module using the get_module method as demonstrated below.
```cpp
// Includes the Test::TestMessenger type for the messenger.
#include "test-messenger.inl"

// The entery point of the program.
int main()
{
	// Instantiation of messenger.
	Test::TestMessenger test_messenger;
	// Pass an int message to messenger.
	test_messenger.pass_message(12);
	// Example of and accessing a module.
	std::cout << "The last int message Module A recieved had value: " << test_messenger.get_module<0>().last_recieved_message << std::endl;
	return 0;
}
```
The messages are passed to all the modules that have the message processor of the message type. The messenger checks for proper message handler on the modules at compile time, which mean the are no runtime overhead for choosing the message processors. 
## Modules
Modules are normal classes/structs that are equipped with proper message processors. Each message processor, processes a certain type of a message. There are three ways to declare a message processor, which is demonstrated in the following examples.
### Module A
```cpp
#pragma once

// Definition of MESSAGE_PROCESSOR macro
#include "messenger-module.inl"

// Used STL libraries
#include <string>
#include <iostream>

namespace Test
{
	// Defintion of Module A
	class ModuleA
	{
		// The structure that is passed as a message. This type is processed by the module itself so it does not need to be visible to other modules.
		struct Report
		{
			// The message holds a string that the processesor will print.
			std::string report; 
		};
	public:

		int last_recieved_message;

		// This is a message processor that will process every message that is of type int.
		// This is one of the three macros that can be used to declare a message processor.
		// Here the return type is set to auto which is availble on C++14 and above.
		// The message to be processed should always be a const Lvalue reference.
		// "const int& message" defines the input argument of the module (the message),
		// and the name of the variable that the message is passed as.
		MESSAGE_PROCESSOR(const int& message)
		{
			last_recieved_message = message;
			Report report;
			report.report = "Processed an int message.";
			// The returned tuple holds a set of messages that will be passed to modules all over again.
			// It is important to note that the order of messages in tuple defines the order in which the messages are passed.
			// In this case first the report, a message of type ModuleA::Report is passed to all the modules, and then a message
			// of type std::string is passed to all the module.
			return std::make_tuple(report, std::to_string(message));
		}

		// This is a message processor that will process every message that is of type ModuleA::Report.
		// "const ModuleA::Report& message" defines the input argument of the module(the message),
		// and the name of the variable that the message is passed as.
		// The " -> std::tuple<>" declares the return type of the message processor, and is supported on C++11 and above.
		MESSAGE_PROCESSOR(const Report& message) -> std::tuple<>
		{
			std::cout << "Module A: " << message.report << std::endl;
			// There are no messages to be passed to modules after returning.
			return std::tuple<>();
		}
	};
}
```
### Module B
```cpp
#pragma once

// Used STL libraries
#include <string>
#include <iostream>

// Definition of MESSAGE_PROCESSOR macro
#include "messenger-module.inl"

namespace Test
{
	// Defintion of Module B
	class ModuleB
	{
		// The structure that is passed as a message. This type is processed by the module itself so it does not need to be visible to other modules.
		struct Report
		{
			std::string report;
		};
	public:

		// This is a message processor that will process every std::string message, this type of message processor
		// declration allows the access to messenger. The messeger is passed as a const Lvalue refrence, the first parameter
		// of the macro specifies the name of the variable the messenger will be passed as. The second parameter of the macro
		// "const std::string& message" defines the input argument of the module(the message), and the name of the variable
		// that the message is passed as.
		// The return type of the message processor is auto and is supported on C++14 and above.
		MESSAGE_PROCESSOR(messenger, const std::string& message)
		{
			Report report;
			report.report = "Recieved a std::string message.";
			// Use messenger to pass a message before returning.
			messenger.pass_message(report);
			std::cout << message << std::endl;
			// There are no messages to be passed after returning.
			return std::tuple<>();
		}

		// This type of message processor declration allows definition of return type, as well as access to messenger.
		// The first parameter of the macro is the return type, the second is the name of the variable that the messenger
		// is passed as, and the third parameter defines the input argument of the module(the message), and the name of 
		// the variable that the message is passed as.
		MESSAGE_PROCESSOR(std::tuple<>, messenger, const Report& message)
		{
			std::cout << "Module B: " << message.report << std::endl;
			// There are no messages to be passed after returning.
			return std::tuple<>();
		}
	};
}
```
## Messages
Any object of any type can be passed as a message. It is to be noticed that the messages are passed as constant Lvalue references. The modules that are to process the message are inferred by the type of the message. This means every module that has a message processor that is capable of processing a message of certain type, will receive the message.