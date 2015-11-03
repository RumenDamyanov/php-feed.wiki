## Example

You can add images in the description tag as html and most readers will display them:

```php
// add img tag in description
$description = '<p>Photo of something.</p><img src="http://foobar.dev/someThing.jpg" height="768" width="1024" />';

// add item (title, author, url, pubdate, description, content, enclosure (optional))
$feed->add('Title', 'Author', 'https://foobar.dev', $date, $description, $content);
```


You can use the enclosure tag (rss 2.0 only) but support for it may vary:

```php
// use enclosure tag (array)
$enclosure = ['url'=>'http://foobar.dev/someThing.jpg','type'=>'image/jpeg'];

// add item (title, author, url, pubdate, description, content, enclosure (optional))
$feed->add('Title', 'Author', 'https://foobar.dev', $date, $description, $content, $enclosure);
```


You can use ```media:content``` tag with ```$feed->addArray()``` (this is still not well tested):

```php
// add item as array with custom tags
$feed->addArray([
'title' => 'someTitle',
'author' => 'someAuthor',
'url' => 'https://someUrl.dev',
'pubdate' => $someDate,
'description' => $someDescription,
'content' => $content,
'media:content' => [
  'url' => 'http://foobar.dev/someThing.jpg',
  'height' => '768',
  'width' => '1024'
],
]);
```