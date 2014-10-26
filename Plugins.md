## Write your own Visitors

Visitors are provided by Visitor-Pattern implemented by [`Nikic's Php-Parser`](https://github.com/nikic/PHP-Parser).
Read the [`docs`](https://github.com/nikic/PHP-Parser/tree/master/doc) to get into the idea of visitor.

To get your own visitor, just create a new Visitor by extending
[`PhpDA\Parser\Visitor\AbstractVisitor`](https://github.com/mamuz/PhpDependencyAnalysis/blob/master/src/Parser/Visitor/AbstractVisitor.php).
Beside this you have to implement one of the follwing Interface to declare the concern:
- `PhpDA\Parser\Visitor\Feature\UsedNamespaceCollectorInterface`
- `PhpDA\Parser\Visitor\Feature\UnsupportedNamespaceCollectorInterface`
- `PhpDA\Parser\Visitor\Feature\NamespacedStringCollectorInterface`

After that you can declare it in the configuration.

## Write your own Formatters

To have an own Formatter to create other Reports, just extend
[`PhpDA\Writer\Strategy\AbstractStrategy`](https://github.com/mamuz/PhpDependencyAnalysis/blob/master/src/Writer/Strategy/AbstractStrategy.php)
or implement [`PhpDA\Writer\Strategy\StrategyInterface`](https://github.com/mamuz/PhpDependencyAnalysis/blob/master/src/Writer/Strategy/StrategyInterface.php)
and declare it in the configuration.