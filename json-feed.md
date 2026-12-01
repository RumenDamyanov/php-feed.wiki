# 📰 JSON Feed

`render('json')` and `toJsonFeed()` write [JSON Feed 1.1](https://www.jsonfeed.org/version/1.1/). The content type is `application/feed+json`.

```php
$feed->setTitle('My Blog Feed');
$feed->setDescription('Latest posts from my blog');
$feed->setLink('https://example.com');
$feed->setFeedUrl('https://example.com/feed.json');
$feed->setAuthor('editor@example.com (Editor)');
$feed->addItem([
    'title' => 'First Post',
    'author' => 'Ada Lovelace',
    'link' => 'https://example.com/posts/first',
    'guid' => 'https://example.com/posts/first',
    'pubdate' => date('c'),
    'description' => '<p>This is my first post.</p>',
    'content_text' => 'This is my first post.',
    'category' => ['news'],
]);

header('Content-Type: application/feed+json; charset=utf-8');
echo $feed->toJsonFeed();
```

| Value | JSON Feed member |
| --- | --- |
| `setLink()` | `home_page_url` |
| `setFeedUrl()` | `feed_url` |
| `setDescription()` | `description` |
| `setLang()` | `language` |
| `setIcon()` | `icon` |
| `setFavicon()` | `favicon` |
| `setAuthor()` | `authors` |
| `guid`, `id`, or `link` | item `id` |
| HTML `description` or `content` | `content_html` |
| Plain `description` or `content_text` | `content_text` |
| `category` | `tags` |
| `enclosure` | `attachments` |

`version` is `https://jsonfeed.org/version/1.1`. An item needs an id and either HTML or plain text. Ids must be unique. `next_url` must not equal `feed_url`.

Discovery:

```php
echo Feed::link('https://example.com/feed.json', 'json', 'JSON Feed');
```

`json` is an allowlisted format. `render('json')` does not treat the format as a view name.
