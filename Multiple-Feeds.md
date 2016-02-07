## How to generate multiple feeds with this package:

For example ``` www.yoursite.com/feedNews ``` will return your news feed, and ``` www.yoursite.com/feedComments ``` will return your comments feed.

### Example route for feedNews:

```php
Route::get('feedNews', function(){

    // create new feed
    $feedNews = App::make("feed");

    // cache the feed for 60 minutes with custom cache key "feedNewsKey"
    $feedNews ->setCache(60, 'feedNewsKey');

    // check if there is cached feed and build new only if is not
    if (!$feedNews ->isCached())
    {
       // creating rss feed with our most recent 20 records in news table
       $news = \DB::table('news')->orderBy('created_at', 'desc')->take(20)->get();

       // set your feed's title, description, link, pubdate and language
       $feedNews ->title = 'Mysite News Feed title';
       $feedNews ->description = 'Mysite News Feed description.';
       $feedNews ->logo = 'http://yoursite.tld/logo.jpg';
       $feedNews ->link = url('feedNews');
       $feedNews ->setDateFormat('datetime'); // 'datetime', 'timestamp' or 'carbon'
       $feedNews ->pubdate = $news[0]->created_at; // date of latest news
       $feedNews ->lang = 'en';
       $feedNews ->setShortening(true); // true or false
       $feedNews ->setTextLimit(100); // maximum length of description text

       foreach ($news as $n)
       {
           // set item's title, author, url, pubdate, description and content
           $feedNews ->add($n->title, $n->author, url($n->slug), $n->created_at, $n->description, $n->content);
       }

    }

    // return your feed ('atom' or 'rss' format)
    return $feedNews ->render('atom');
```

### Example route for feedComments:

```php
Route::get('feedComments', function(){

    // create new feed
    $feedComments = App::make("feed");

    // cache the feed for 60 minutes with custom cache key "feedCommentsKey"
    $feedComments->setCache(60, 'feedCommentsKey');

    // check if there is cached feed and build new only if is not
    if (!$feedComments->isCached())
    {
       // creating rss feed with our most recent 20 recors in jobs table
       $comments = \DB::table('comments')->orderBy('created_at', 'desc')->take(20)->get();

       // set your feed's title, description, link, pubdate and language
       $feedComments->title = 'Mysite Comments Feed title';
       $feedComments->description = 'Mysite Comments Feed description.';
       $feedComments->logo = 'http://yoursite.tld/logo.jpg';
       $feedComments->link = url('feedComments');
       $feedComments->setDateFormat('datetime'); // 'datetime', 'timestamp' or 'carbon'
       $feedComments->pubdate = $comments[0]->created_at; // date of latest news
       $feedComments->lang = 'en';
       $feedComments->setShortening(true); // true or false
       $feedComments->setTextLimit(100); // maximum length of description text

       foreach ($comments as $c)
       {
           // set item's title, author, url, pubdate, description and content
           $feedComments->add($c->title, $c->author, url($c->slug), $c->created_at, $c->description, $c->content);
       }

    }

    // return your feed ('atom' or 'rss' format)
    return $feedComments->render('atom');
```

### Example links to your feeds :

```php
// between ``<head></head>``

Feed::link(url('feedNews'),'atom','Feed: News','en');
Feed::link(url('feedComments'),'atom','Feed: Comments','en');
```