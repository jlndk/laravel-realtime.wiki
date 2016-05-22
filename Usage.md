Add event mappings to `app/Providers/RealtimeEventServiceProvider.php`

``` php
/**
 * The event listener mappings for the application.
 *
 * @var array
 */
protected $listen = [
    /**
     * This is the wamp event name
     * that the server listens for
     */
    'com.myapp.hello' => [
        /**
         * This is the laravel event(s)
         * that gets fired
         */
        'App\Events\TestEvent'
    ]
];
```

Then start the realtime server with artisan

``` bash
$ php artisan realtime:start
```

Now you can connect to the server, as you would with any other WAMPv2 router.

An example with autobahn.js, could be

``` js
var autobahn = require('autobahn');

var connection = new autobahn.Connection({
    url: 'ws://127.0.0.1:9090/',
    realm: 'realm1'
});

connection.onopen = function(session) {

    var button = document.querySelector(".button");

    button.addEventListener("click", function() {
        session.publish('com.myapp.hello', ['Hello from javascript!']);
    });

    // subscribe to a topic
    function onMyAppHello(args) {
        console.log("Event:", args[0]);
    }

    session.subscribe('com.myapp.hello', onMyAppHello);
};

connection.open();
```

More examples will be added later.