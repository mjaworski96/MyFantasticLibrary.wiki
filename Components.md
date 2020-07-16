# Components

## Usage
Note that if you load component more than once, each instance of LoadedComponent class will produce own singleton. Default configuration filename is config.cfg

### Creating components
To create component you have to:
1. Implement interface or abstract class which is component contract.
2. Add ComponentAttribute to your class

### Using components
If you want use component you must:
1. Specify interface or abstract class which is component contract.
2. Create component
3. (Optionally) Write config file.
4. Load component using Loader class. If you write config file (3.) you can load componens from configuration. Otherwise you must specify which component you want use directly in code.

**IMPORTANT If you place your component .dll file in directory other than root directory, this directory CAN'T contain ComponentContract.dll**

## Config file syntax
```
<components>
   <firstComponent>
      <type>Full intarface or abstract class name (namespace + class name), Assembly Name</type>
      <name>Implemented component name</name>
      <directory>Path to directory where implemented components are placed</directory>
      <version>Version of implemented component</version>
      <publisher>Publisher of implemented  component</publisher>
   </firstComponent>
</components>
```
Config file must contains custom root (see [Configuration](Configuration)). <br/>
Field components is collection, you can specify many components in this field. <br/>
Fields version, and publisher are optional.
