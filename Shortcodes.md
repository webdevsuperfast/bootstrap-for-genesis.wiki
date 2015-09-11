With the power of WordPress shortcodes, the theme comes with awesome Bootstrap shortcodes to be use on your site. These shortcodes supports [nested shortcodes](http://codex.wordpress.org/Shortcode_API#Nested_Shortcodes) by default.

### Badges

Arguments:
* `class` - Add pre-defined Bootstrap or own class. Adds `badge` class by default.

Example:
```
[badge]1[/badge]
```

### Buttons

Arguments:
* `class` - Add pre-defined Bootstrap button classes or your own custom class. Adds `btn` class by default.
* `link` - Add links to your buttons. This will change `button` into `a` tag.

Example:
```
[button class="btn-lg btn-primary" link="http://getbootstrap.com"]This is a primary button[/button]
```

### Alerts

Arguments:
* `class` - Add pre-defined Bootstrap alert class or your own custom class. `alert` classes is added by default.

Example:
```
[alert class="alert-info"]<strong>Well done!</strong> You successfully read this important alert message.[/alert]
```

### Labels

Arguments:
* `class` - Add pre-defined Bootstrap label class or your own. `label` class is added by default.

Example:
```
[label class="label-default"]Default[/label]
```

### Thumbnails

Arguments:
* `class` - Add pre-defined Bootstrap thumbnail class or your own. `thumbnail` class is added by default.
* `image` - Image url.
* `link` - Link to which your image will go. If nothing is set it will wrap the image inside a `div` tag.
* `alt` - Adds `alt` attribute into the image.

Example:
```
[thumbnail link="#" image="http://example.com/wp-content/uploads/2015/08/4-predone.jpg"]
```

### Text

Arguments:
* `class` - Add pre-defined Bootstrap text class or your own. `text` class added by default.
* `wrap` - wrap the text inside an `html` tag. Defaults to `p` tag.

Example:
```
[text]Fusce dapibus, tellus ac cursus commodo, tortor mauris nibh.[/text]
```