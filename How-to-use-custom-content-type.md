## Example

If you want to use custom ```content-type``` header for your feeds:

```php
// first you need to set new value (e.g. "text/xml") for your feed
$feed->ctype = "text/xml";

// before calling the render() function
return $feed->render('rss');
```

This value will be used instead of the default value for rss and atom formats.