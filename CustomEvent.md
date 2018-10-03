<h1>Custom Events</h1>

Custom events are events that are created and dispatcher by the developer from their own code. These events allow for easier refactoring, exposing events to plugins, and many other uses.

<h2>Creating a custom event</h2>

<pre><code>from libevent import CustomEvent

my_event = CustomEvent()</code></pre>

<h2>Binding</h2>

To add a handler to a desired event, use the bind method and pass the handler(s) as parameters.

<pre><code>def my_handler():
    print("This is my example handler")

my_event.bind(my_handler)</code></pre>

<h2>Dispatching</h2>

When a developer creates a custom event, they are also responsible for dispatching it when appropriate. To dispatch a custom event, call it as if you were invoking a function. You can pass arguments to the custom event that will be passed to handlers.

<code>my_event()</code>

will print

<code>This is my example handler</code>

<h2>Unbinding</h2>

After a handler is no longer intended to be bound to an even, it can be removed with the unbind method.

<code>my_event.unbind(my_handler)</code>