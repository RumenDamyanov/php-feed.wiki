# PHP Feed Examples

This directory contains comprehensive examples showing how to use the php-feed package with different frameworks and scenarios.

## 📁 Available Examples

### Framework-Specific Examples
- **[Laravel Examples](./laravel)** - Using php-feed with Laravel framework
- **[Symfony Examples](./symfony)** - Using php-feed with Symfony framework  
- **[Plain PHP Examples](./plain-php)** - Using php-feed with vanilla PHP

### Feature Examples
- **[Basic Feed](./basic-feed)** - Simple RSS/Atom feed generation
- **[Multiple Feeds](./multiple-feeds)** - Creating different feeds for different content types
- **[Caching](./caching)** - Implementing feed caching for better performance
- **[Custom Views](./custom-views)** - Using your own feed templates
- **[Feed Links](./feed-links)** - Generating feed discovery links
- **[Advanced Features](./advanced-features)** - Categories, enclosures, and more

### Complete Applications
- **[Blog Feed Example](./blog-feed)** - Complete blog feed implementation
- **[News Feed Example](./news-feed)** - Multi-category news feed
- **[E-commerce Feed](./e-commerce-feed)** - Product feeds for e-commerce

## 🚀 Quick Start

For the fastest setup, check out the [Basic Feed](./basic-feed) example, which shows the simplest way to get started:

```php
use Rumenx\Feed\FeedFactory;

$feed = FeedFactory::create();
$feed->setTitle('My Feed');
$feed->setDescription('Latest updates');
$feed->setLink('https://example.com');

$feed->addItem([
    'title' => 'Hello World',
    'author' => 'John Doe', 
    'link' => 'https://example.com/hello',
    'pubdate' => date('c'),
    'description' => 'First post content'
]);

echo $feed->render('rss');
```

## 📚 Documentation

For complete API documentation, see the main [README.md](../README.md) file.

## 🆕 What's New in v1.0

All examples have been updated for the new framework-agnostic architecture:

- ✅ **Factory Method**: Use `FeedFactory::create()` instead of service providers
- ✅ **Modern PHP**: PHP 8.3+ with strict typing and modern syntax
- ✅ **Framework Agnostic**: Works with any framework or plain PHP
- ✅ **Array-based Items**: Use `addItem([...])` instead of individual parameters
- ✅ **Fluent Interface**: Chain methods for cleaner code
- ✅ **Better Type Safety**: Full type declarations and PHPStan compliance

## 🔄 Migrating from v0.x

If you're upgrading from older versions, the main changes are:

```php
// Old way (v0.x)
$feed = App::make("feed");
$feed->title = 'My Feed';
$feed->add($title, $author, $url, $date, $description, $content);

// New way (v1.x) 
$feed = FeedFactory::create();
$feed->setTitle('My Feed');
$feed->addItem([
    'title' => $title,
    'author' => $author, 
    'link' => $url,
    'pubdate' => $date,
    'description' => $description
]);
```

See individual examples for complete migration patterns.
