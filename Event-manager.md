* Run-time event manager
  * Event types are defined at compile-time
  * Event handlers are pushed back at run-time
  * Each event type can be registered with several handlers at run-time
  * Each event handler is of type std::function
* Compile-time event manager
  * Event types are defined at compile-time
  * Event handlers are pushed back at compile-time
  * Each event type can be registered with several handlers, but only at compile-time
  * Each event handler is a class, with a public static function for triggerring