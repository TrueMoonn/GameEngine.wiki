# Plugins

A plugin is a group of object, either Component or System, that will be used by our engine to create games.

## APlugin

APlugin is an abstract class that is used as a factory by the PluginManager to load either Components or Systems

This class store lambda function to load a component or a system to the entity directly using the Registry stored in a std::reference_wrapper

```bash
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