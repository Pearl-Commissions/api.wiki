Yaml Configuration API for bungeecord and spigot

# Classes
Here is a list of the classes for this package and their methods / fields
### PearlSection
* void set(String path, T value) -> Set new value at specified path
* get(String path, T defaultVale) -> Get current value at specified path
* PearlSection getSection(String path) -> Get or create section at specified path
* getString(String path, String defaultValue)
* getBoolean(String path, boolean defaultValue)
* getInteger(String path, int defaultValue)
* double getDouble(String path, double defaultValue)
* float getFloat(String path, float defaultValue)
* List<T> getList(String path, List<T> defaultValue)
* List<String> getStringList(String path, List<String> defaultValue)
* List<String> getColoredList(String path, List<String> defaultValue) -> Create a copy of the list with translated following color codes: '&'
* Set<String> getKeys();
* Map<String, Object> getEntries()
### PearlConfiguration (extends PearlSection)
* load() -> Load the configuration from the current file
* save() -> Save the configuration to the current file
* getFile() -> Get the current file
### ConfigurationType (Enumeration)
* SIMPLE -> Basic configuration type for a standard usage
* DYNAMIC -> Work with following annotations: ConfigurationHeader, ConfigurationPath, ConfigurationKeys
### PearlConfigurationManager
* PearlConfiguration loadConfiguration(Object instance, File file, ConfigurationType type) -> Create a new configuration

If you are using a dynamic configuration the instance must be the parent class where you use your annotations
### ConfigurationHeader (Annotation)
Used over classes
* String[] value() -> Comments displayed at the top of your config
### ConfigurationPath (Annotation)
Used on fields
* String value() -> The path where your value will be stored
* String[] comments() -> The displayed comments over your path
* String commentPath() -> The path where you want to display your comments (Will display on the default path if not specified)
### ConfigurationKeys (Annotation)
The current field must be annotated with ConfigurationPath to work and it must be an instance of the class "ConfigurationList"
* String[] keyComments() -> Define the comments to be displayed on every key
* String[] defaultKeys() -> Create default keys if the current path is empty
### ConfigurationList
* ConfigurationPart create(String key) -> Called when a configuration part needs to be created
### ConfigurationPart
* loaded() -> Called when every fields of the part has been loaded
* getName() -> get the name of the part (for configuration keys)

# Examples
## Create a Simple Configuration
```java
public class Example {

    public Example(File file) {
        PearlConfiguration configuration = PearlAPI.getInstance().getConfigurationManager().loadConfiguration(this, file, ConfigurationType.SIMPLE);
        configuration.load();
        configuration.save();
    }
}

```
## Create a Dynamic Configuration
**Simple values example**
```java
@ConfigurationHeader({
        "Created by Bramsou",
        " ",
        ":)"
})
public class Example {

    @ConfigurationPath(value = "example-value", comments = "This is an example comment")
    public int exampleValue = 10;
    @ConfigurationPath("example-section")
    public ExamplePart exampleSection = new ExamplePart();

    public Example(File file) {
        PearlConfiguration configuration = PearlAPI.getInstance().getConfigurationManager().loadConfiguration(this, file, ConfigurationType.DYNAMIC);
        configuration.load();
        configuration.save();
    }
}
```
**Configuration Part example**
```java
public class ExamplePart extends ConfigurationPart {

    @ConfigurationPath(value = "sub-value", comments = "This is an example value of the section named 'example-section'")
    public String value = "Hello !";

    @Override // Called after the load of the configuration
    public void loaded() {
        System.out.println("Loaded with value: " + this.value);
    }
}
```
**Configuration Keys example**
```java
@ConfigurationPath(value = "example-section.keys")
@ConfigurationKeys(defaultKeys = "defaultKey")
public ConfigurationList<ExampleKey> keys = new ConfigurationList<ExampleKey>(Collections.singletonList(new ExampleKey())) { // A collection need to be specified in the constructor parameters to create the default keys
    @Override
    public ConfigurationPart create(String key) { // Called when a new key needs to be created
        return new ExampleKey();
    }
};
```
```java
public class ExampleKey extends ConfigurationPart {
    
    @ConfigurationPath("value")
    public int value = 150;
    @ConfigurationPath("register")
    public boolean register = true;

    @Override
    public void loaded() {
        System.out.println("Loaded key named: " + this.getName());
    }
}
```
