# Plugins

A plugin is a group of object, either Component or System, that will be used by our engine to create games.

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
│   └── <Plugin_name>.hpp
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