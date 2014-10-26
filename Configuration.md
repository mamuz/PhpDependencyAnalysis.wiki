## Available Configs

Name             | Type              | Description
---------------- | ----------------- | -----------
*source*         | `string`          | Directory to find files to analyze
*filePattern*    | `string`          | Pattern to match files inside *source* to analyze
*ignore*         | `string`, `array` | Optional: Ignoring directories inside *source*
*formatter*      | `string`          | Output Formatter; must be declared with a [`FQN`](http://en.wikipedia.org/wiki/Fully_qualified_name)
*target*         | `string`          | File path to write output
*visitor*        | `array`           | Optional: Indexed list of visitors to use; each visitor must be declared with a [`FQN`](http://en.wikipedia.org/wiki/Fully_qualified_name)
*visitorOptions* | `array`           | Optional: Associative list modelled by Visitor-FQN => Properties

### *visitor* Config

FQN                                                  | Description
---------------------------------------------------- | ------------------------------------------
*PhpDA\Parser\Visitor\TagCollector*                  | Collects found namespaces in DocBlocks to declare it as a dependency
*PhpDA\Parser\Visitor\SuperglobalCollector*          | Collects [`PHP-Superglobals`](http://php.net/manual/en/language.variables.superglobals.php) to declare it as a dependency
*PhpDA\Parser\Visitor\UnsupportedEvalCollector*      | Collects `eval` expressions to log it as `Unsupported`
*PhpDA\Parser\Visitor\UnsupportedFuncCollector*      | Collects dynamic function handler, such as `create_function` to log it as `Unsupported`
*PhpDA\Parser\Visitor\UnsupportedVarCollector*       | Collects dynamic variable declarations, such as `$$x` to log it as `Unsupported`
*PhpDA\Parser\Visitor\UnsupportedGlobalCollector*    | Collects `global $foo` expressions to log it as `Unsupported`
*PhpDA\Parser\Visitor\NamespacedStringCollector*     | Collects strings which looks like a namespace to log it as `NamespacedString`
*PhpDA\Parser\Visitor\IocContainerAccessorCollector* | Collects accessor methods which looks like a object retrieval to log it as `NamespacedString`

**NOTICE**
 - Unsupported Collector adds a `§` as Namespace-Prefix to avoid conflicts.
 - NamespacedStrings Collector adds a `?` as Namespace-Prefix to avoid conflicts.

### *visitorOptions* Config

Each visitor is configurable by setting *visitorOptions*.

Property         | Type      | Description
---------------- | --------- | -----------
*excludePattern* | `string`  | Ignore namespaces where pattern is matched. Default is `null`, which means that filter is disabled
*minDepth*       | `integer` | Ignore namespaces where count of subnamespaces is less than defined. Default is `0`, which means that filter is disabled
*sliceOffset*    | `integer` | Filter namespaces with [`array_slice`](http://php.net/manual/en/function.array-slice.php) on subnamespaces. Default is `null`, which means that filter is disabled
*sliceLength*    | `integer` | Filter namespaces with [`array_slice`](http://php.net/manual/en/function.array-slice.php) on subnamespaces. Default is `null`, which means that filter is disabled
