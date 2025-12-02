# Main Example

```c++
#include <toml++/toml.hpp>

#include <ECS/Registry.hpp>
#include <plugin/PluginManager.hpp>

int main(void) {
    // setup the ECS registry
    ECS::Registry reg;

    // load plugins for the 'plugins/' folder
    te::PluginManager::loadPlugins(reg);
   
    // load what we need
    toml::table params = toml::load_file("path/to/file.toml");
    te::PluginManager::loadComponent("component_name", 0, params);
    te::PluginManager::loadSystem("system_name");

    // main loop of the game
    while (1) {
        reg.runSystems();
    }
}
```

# Plugins

A plugin is a factory of object, either Component or System, that will be used by our engine to create games.

## APlugin

APlugin is an abstract class that is used as a factory by the PluginManager to load either Components or Systems

This class store lambda function to load a component or a system to the entity directly using the Registry stored in a std::reference_wrapper

```c++
namespace te {

typedef std::function<void(ECS::Registry&, const ECS::Entity&, const toml::table&)> cmpt_builder;
typedef std::function<void(ECS::Registry&)> sys_builder;

class APlugin {
	public:    
		explicit APlugin(ECS::Registry& reg);
		void createComponent(const std::string& name, const ECS::Entity& e, const toml::table& json);
                void createSystem(const std::string& name);
                std::vector<std::string> getComponents(void) const;
                std::vector<std::string> getSystems(void) const;
	protected:
	        std::unordered_map<std::string, cmpt_builder> _components;
		std::unordered_map<std::string, sys_builder> _systems;
	private:
		std::reference_wrapper<ECS::Registry> _reg;};
		
}  // namespace te
```

## Create Plugin

When creating a new plugin we simply create a new class, who inherit of this one, and override the constructor to setup our own component or system.

For this we need to create this base files:
```text
<plugin_name>
├── CMakeLists.txt
├── include
│   ├── <plugin_name>
│   │   ├── components
│   │   │   ├── <component_01>.hpp
│   │   │   └── ...
│   │   ├── factory.hpp
│   │   └── systems
│   │       ├── <system_01>.hpp
│   │       └── ...
│   └── <Plugin_name>.hpp  // This file will be used to regroup every header files in one (not mandatory)
└── src
    ├── components
    │   ├── <component_01>.cpp
    │   └── ...
    ├── factory.cpp
    └── systems
        ├── <system_01>.cpp
        └── ...
```
*This diagram is an example and is not mandatory. If you want you can implement your own architecture as soon as you use our APlugin class.*

### Create Component

A component is simply a data container, you can see it as a Class, a Struct or any type of data storer you want (even just an integer).

This component need to be written in a header file directly in your plugin folder. *see above* `<component_01>.hpp`.

Then, if needed, create a cpp file for raw code. *see above* `<component_01>.cpp`

### Create System

A system is a function that will interact with component to create life in your game.

The prototype is as follow `void (*)(ECS::Registry&)` as ECS::Registry is our implementation of the ECS Registry and is necessary to interact with components

Same as the component the prototype need to be written directly in your plugin folder. *see above* `<system_01>.hpp`

And then create a cpp file for the function code. *see above* `<system_01>.cpp`

### CMakeLists.txt
Here is the template we use when we compile our dynamic library.
```cmake
project(<plugin_name>)

#/ Library \#
add_library(${PROJECT_NAME} SHARED
    ${PROJECT_SOURCE_DIR}/src/factory.cpp

    #COMPONENTS
    ${PROJECT_SOURCE_DIR}/src/components/<component_01>.cpp
    ...

    #SYSTEMS
    ${PROJECT_SOURCE_DIR}/src/systems/<system_01>.cpp
    ...
)
add_library(plugins::<plugin_name> ALIAS ${PROJECT_NAME})

target_include_directories(${PROJECT_NAME}
    PUBLIC
        ${PROJECT_SOURCE_DIR}/include
        ${TE_HDR_DIR}  ## path to the header folder of the engine library
)

target_link_libraries(${PROJECT_NAME}
    PUBLIC
        TrueEngine  ## link the engine library
)
```
*Same as the architecture, this way of coding is not mandatory but this is a simple example of what is needed.*

It is necessary to link our library (TrueEngine) when you compile your programme since you we use te::APlugin.

### Create our factory

To create a usable factory you simply need to
* Create a class that inherit from te::APlugin
* Overwrite the constructor to add your lambda functions
* Create an extern "C" function as entrypoint for our PluginManager

Theses functions will be written as follow

**Header** *factory.hpp*
```c++
#pragma once
    #include <memory>

    #include <ECS/Registry.hpp>  // our implementation of ECS registry included in our TrueEngine library
    #include "plugin/APlugin.hpp"


class _Plugin_name_ : public te::APlugin {
 public:
    explicit _Plugin_name_(ECS::Registry& reg);  // overwrite of the constructor of APlugin
};

// function that return a std::unique_ptr of our class.
// THE NAME IS IMPORTANT AS IT IS USED BY THE PluginManager
extern "C" {
    std::unique_ptr<_Plugin_name_> get_pfactory(ECS::Registry& reg) {
        return std::make_unique<_Plugin_name_>(reg);
    }
}

```
**Source** *factory.cpp*

>Now we create the source file to create our constructor with the necessary to create components or systems
```c++
_Plugin_name_::_Plugin_name_(ECS::Registry& reg) : te::APlugin(reg) {
    ...
    // Add lambda to create system or composant
    ...
}
```
>To register a component you can simply add a new node to the std::unordered_map of the APlugin like this.
```c++
    ...
    // registrer the component to the registry
    reg.registerComponent<_Composant_01_>();

    // create a lambda that create the component at the wanted entity index
    _components[_composant_01_name_] = [](ECS::Registry& reg, const ECS::Entity& e, const toml::table& params) {
        // parse parameter
        reg.addComponent(e, _Component_01_(...))  // create our component directly to the ECS registry
    };
    ...
```
*To parse the parameters we use an external library called [**tomlplusplus**](https://marzer.github.io/tomlplusplus/index.html) don't hesitate to check for the documentation to see how to parse toml::table*

>And for the system this is the same but simpler.
```c++
    ...
    _systems[_system_01_name_] = [](ECS::Registry& reg) {
        // add the system (function) to our ECS registry
        reg.addSystem(&_system_01_);
    };
    ...
```
## Use Plugin

To use plugin you need to load the dynamic lib you just created. So you need to compile your library of course first and put the `plugin.so` file in the `plugins/` folder at the root of your project.

Your project should look like that:
```text
.
├── CMakeLists.txt
├── include
│   └── ...
├── plugins
│   ├── plugin.so  // your plugin you just added to the folder
│   └── ...
└── src
    ├── main.cpp
    └── ...
```

### Raw use
Then in the main, to use the plugin you will need to use the `te::PluginManager` and the `ECS::Registry`
```c++
#include <plugin/PluginManager.hpp>

int main(void)
{
    ...

    // create base setup for the game to run
    ECS::Registry reg;
    te::PluginManager::loadPlugins(reg);

    // create a system into the ECS registry
    te::PluginManager::loadSystem("_system_01_name_");

    // create a component for the entity 14
    ECS::Entity entity = 14;
    toml::table parameters = toml::parse_file("path/to/component/parameters")
    te::PluginManager::loadComponent("_component_01_name", entity, parameters);

    ...
}
```

### MapLoader

> comming soon
