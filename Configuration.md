# CONFIGURATION
Configuration project allows to configure programs. It uses file (default config.xml).

## Usage
Configuration class allows to Load and Save configuration. You can use whole configuration or just part of it (Field class). It allows to nest one project config in other project config. If you need access to collection you should use Fields property of Field class

## Config File Syntax
All simple values are strings. You must directly convert it to others types.
<br/>
Note that root element is ignored.

### Simple Value:
```
<root>
    <key>value</key>
<root>
```
**Path to key is key not root.key**
### Complex Value
```
<root>
    <key>
        <key1>value1</key1>
        <key2>value2</key2>
    </key>
</root>
```
### Colections
```
<root>
    <key>
        <item>
            <key2>value1</key2>
            <key3>value2</key3>
        </item>
        <item>
            <key2>value1</key2>
            <key3>value2</key3>
        </item>
    </key>
<root>
OR
<root>
    <key>
        <item>value1</item>
        <item>value2</item>
    </key>
<root>
```
Item element name does not matter. Collection values are iterated, not called by path.
<br/>
If you call collection item by its name you will get first element.