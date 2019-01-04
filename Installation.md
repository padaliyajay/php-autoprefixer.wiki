## With composer
Simply add a dependency on padaliyajay/php-autoprefixer to your composer.json file

```
composer require padaliyajay/php-autoprefixer
```

## Without composer
Download dependency library [sabberworm/php-css-parser](https://github.com/sabberworm/PHP-CSS-Parser).
Include the following files in your project
```
<?php
// Files of sabberworm/php-css-parser
require_once 'PHP-CSS-Parser/lib/Sabberworm/CSS/Renderable.php';
require_once 'PHP-CSS-Parser/lib/Sabberworm/CSS/Settings.php';
require_once 'PHP-CSS-Parser/lib/Sabberworm/CSS/OutputFormat.php';
require_once 'PHP-CSS-Parser/lib/Sabberworm/CSS/Parser.php';
require_once 'PHP-CSS-Parser/lib/Sabberworm/CSS/Value/Value.php';
require_once 'PHP-CSS-Parser/lib/Sabberworm/CSS/Value/PrimitiveValue.php';
require_once 'PHP-CSS-Parser/lib/Sabberworm/CSS/Value/URL.php';
require_once 'PHP-CSS-Parser/lib/Sabberworm/CSS/Value/ValueList.php';
require_once 'PHP-CSS-Parser/lib/Sabberworm/CSS/Value/CSSFunction.php';
require_once 'PHP-CSS-Parser/lib/Sabberworm/CSS/Value/CalcFunction.php';
require_once 'PHP-CSS-Parser/lib/Sabberworm/CSS/Value/RuleValueList.php';
require_once 'PHP-CSS-Parser/lib/Sabberworm/CSS/Value/CalcRuleValueList.php';
require_once 'PHP-CSS-Parser/lib/Sabberworm/CSS/Value/CSSString.php';
require_once 'PHP-CSS-Parser/lib/Sabberworm/CSS/Value/LineName.php';
require_once 'PHP-CSS-Parser/lib/Sabberworm/CSS/Value/Color.php';
require_once 'PHP-CSS-Parser/lib/Sabberworm/CSS/Value/Size.php';
require_once 'PHP-CSS-Parser/lib/Sabberworm/CSS/Comment/Commentable.php';
require_once 'PHP-CSS-Parser/lib/Sabberworm/CSS/Comment/Comment.php';
require_once 'PHP-CSS-Parser/lib/Sabberworm/CSS/Rule/Rule.php';
require_once 'PHP-CSS-Parser/lib/Sabberworm/CSS/Property/Selector.php';
require_once 'PHP-CSS-Parser/lib/Sabberworm/CSS/Property/AtRule.php';
require_once 'PHP-CSS-Parser/lib/Sabberworm/CSS/Property/Charset.php';
require_once 'PHP-CSS-Parser/lib/Sabberworm/CSS/Property/CSSNamespace.php';
require_once 'PHP-CSS-Parser/lib/Sabberworm/CSS/Property/Import.php';
require_once 'PHP-CSS-Parser/lib/Sabberworm/CSS/RuleSet/RuleSet.php';
require_once 'PHP-CSS-Parser/lib/Sabberworm/CSS/RuleSet/AtRuleSet.php';
require_once 'PHP-CSS-Parser/lib/Sabberworm/CSS/RuleSet/DeclarationBlock.php';
require_once 'PHP-CSS-Parser/lib/Sabberworm/CSS/CSSList/CSSList.php';
require_once 'PHP-CSS-Parser/lib/Sabberworm/CSS/CSSList/KeyFrame.php';
require_once 'PHP-CSS-Parser/lib/Sabberworm/CSS/CSSList/CSSBlockList.php';
require_once 'PHP-CSS-Parser/lib/Sabberworm/CSS/CSSList/AtRuleBlockList.php';
require_once 'PHP-CSS-Parser/lib/Sabberworm/CSS/CSSList/Document.php';
require_once 'PHP-CSS-Parser/lib/Sabberworm/CSS/Parsing/SourceException.php';
require_once 'PHP-CSS-Parser/lib/Sabberworm/CSS/Parsing/OutputException.php';
require_once 'PHP-CSS-Parser/lib/Sabberworm/CSS/Parsing/UnexpectedTokenException.php';

// Files of PHP autoprefixer
require_once '../lib/Padaliyajay/PHPAutoprefixer/autoprefixer.php';

require_once '../lib/Padaliyajay/PHPAutoprefixer/Vendor.php';
require_once '../lib/Padaliyajay/PHPAutoprefixer/Vendor/Vendor.php';
require_once '../lib/Padaliyajay/PHPAutoprefixer/Vendor/IE.php';
require_once '../lib/Padaliyajay/PHPAutoprefixer/Vendor/Mozilla.php';
require_once '../lib/Padaliyajay/PHPAutoprefixer/Vendor/Webkit.php';

require_once '../lib/Padaliyajay/PHPAutoprefixer/Parse/Property.php';
require_once '../lib/Padaliyajay/PHPAutoprefixer/Parse/Rule.php';
require_once '../lib/Padaliyajay/PHPAutoprefixer/Parse/Selector.php';
require_once '../lib/Padaliyajay/PHPAutoprefixer/Compile/AtRule.php';
require_once '../lib/Padaliyajay/PHPAutoprefixer/Compile/RuleSet.php';
require_once '../lib/Padaliyajay/PHPAutoprefixer/Compile/DeclarationBlock.php';
```