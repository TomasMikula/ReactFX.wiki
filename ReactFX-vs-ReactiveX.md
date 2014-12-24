[ReactiveX](http://reactivex.io/) (Reactive Extensions) is a _"framework for asynchronous programming with observable streams."_ Implementations in multiple languages exist, such as [RxJava](https://github.com/ReactiveX/RxJava/wiki) (Reactive Extensions for the JVM).

## Synchronous vs Asynchronous

The key difference from ReactiveX is that event propagation in ReactFX is (almost always) _synchronous_.

This is consistent with change propagation in JavaFX bindings.

Synchronous event propagation allows for more coordination between event streams, which in the end gives tools to eliminate _glitches_ (temporary inconsistencies in observable state). With ReactiveX, one has to settle for _eventual consistency_, which in the context of UI programming would result in UI glitches.

The only exceptions to synchronous event propagation are asynchronous operations like [await](http://www.reactfx.org/javadoc/stable/org/reactfx/CompletionStageStream.html#await--), [successionEnds](http://www.reactfx.org/javadoc/stable/org/reactfx/EventStream.html#successionEnds-java.time.Duration-) or [threadBridge](http://www.reactfx.org/javadoc/stable/org/reactfx/EventStream.html#threadBridge-java.util.concurrent.Executor-java.util.concurrent.Executor-).

## Tailored for JavaFX and other single-threaded models

Event propagation in ReactFX stays within one thread (except, obviously, for [threadBridge](http://www.reactfx.org/javadoc/stable/org/reactfx/EventStream.html#threadBridge-java.util.concurrent.Executor-java.util.concurrent.Executor-)). This means that when an event source produces events on one thread, you don't have to worry that they will be delivered on a different thread. In the context of JavaFX, this means that you don't have to wrap UI manipulating actions in [Platform.runLater](http://docs.oracle.com/javase/8/javafx/api/javafx/application/Platform.html#runLater-java.lang.Runnable-) if the events leading to the action originated from the JavaFX application thread.

ReactFX contains a bunch of JavaFX specific [adapters](https://github.com/TomasMikula/ReactFX#event-streams-in-javafx) and other utilities, such as JavaFX-based [timers](http://tomasmikula.github.io/blog/2014/06/04/timers-in-javafx-and-reactfx.html).