Below are examples using GroovyFX and Groovy to make things more concise. I didn't get around to building an EventStream that does super complex things that would be difficult to implement using only ChangeListeners, but it shouldn't be too hard for anyone to follow along and get a general idea for how this library can aid them.

````groovy
import javafx.beans.property.SimpleBooleanProperty
import javafx.scene.input.KeyCode
import javafx.scene.input.KeyEvent
import javafx.scene.input.MouseEvent
import javafx.scene.paint.Color
import javafx.scene.shape.Circle
import javafx.scene.shape.Rectangle
import org.reactfx.EventStream
import org.reactfx.EventStreams
import java.util.function.Consumer

import static groovyx.javafx.GroovyFX.start

start {
    stage(title: "Other ReactiveFX Examples", primary: true, visible: true) {
       scene(id: "scene", width: 500, height: 500) {
            pane(id:"pane")
        }
    }
    // GroovyFX uses SceneGraphBuilder to build the initial UI. I am referencing the Scene
    //  when I type 'scene' and the Pane when I type 'pane'

    Rectangle r = new Rectangle(20, 20, Color.BLUE)
    pane.getChildren().add(r)

    // Read: mouseEnteredScene will emit a MouseEvent whenever a MOUSE_ENTERED event is handled (not filtered) by Scene
    EventStream<MouseEvent> mouseEnteredScene = EventStreams.eventsOf(scene, MouseEvent.MOUSE_ENTERED)

    // Read: whenever mouseEnteredScene emits an event (which will always be a MouseEvent),
    //     call the accept method, passing the event as its argument
    //     (at this point, not much different than "addEventHandler(new EventHandler...)"  )

        // Example written in Java
    mouseEnteredScene.subscribe(new Consumer<MouseEvent>() {
        @Override
        void accept(MouseEvent mouseEvent) {
            r.relocate(mouseEvent.getX(), mouseEvent.getY())
        }
    })

        // Equivalent written in Groovy: more concise than Java when using Closures
    mouseEnteredScene.subscribe({ MouseEvent event ->
        r.relocate(event.getX(), event.getY())
    })

        // Equivalent written in Groovy: even more concise: "it" understood to be the
        //   MouseEvent event parameter
    mouseEnteredScene.subscribe({ r.relocate(it.x, it.y) })


    // EventStream explanations and their examples

    // Read: whenever scene handles a Key_Pressed event, anyKeyPressed will emit that event.
    EventStream<KeyEvent> anyKeyPressed = EventStreams.eventsOf(scene, KeyEvent.KEY_PRESSED)
    anyKeyPressed.subscribe({ println "A key was pressed!" })
    // Read: whenever scene handles a Key_Released event, anyKeyReleased will emit that event
    EventStream<KeyEvent> anyKeyReleased = EventStreams.eventsOf(scene, KeyEvent.KEY_RELEASED)
    anyKeyReleased.subscribe({ println "A key was released!" })

    // Read: whenever either anyKeyPressed or anyKeyReleased emits a KeyEvent,
    //   keyPressedOrReleased emits that same KeyEvent
    EventStream<KeyEvent> keyPressedOrReleased = EventStreams.merge(anyKeyPressed, anyKeyReleased)
    keyPressedOrReleased.subscribe({ println "A key was either pressed or released! I don't know which!" })

    // Read: onlyControlEvents emits a KeyEvent only if the KeyCode of the event emitted by
    //   keyPressedOrReleased equals KeyCode.Control
    EventStream<KeyEvent> onlyControlEvents = keyPressedOrReleased.filter({it.getCode() == KeyCode.CONTROL})
    onlyControlEvents.subscribe({ println "The control key was either pressed or released!" })

    // Read: controlDownEvents emits the boolean value of 'controlDown' from the event
    //   emitted by onlyControlEvents
    EventStream<Boolean> controlDownEvents = onlyControlEvents.map({it.controlDown})
    controlDownEvents.subscribe({ println "ControlDownEvents EventStream: Is Control down? $it" })

    // Well, that's inefficient! Why not just do it in one line?
    // Read: whenever anyKeyPressed emits an event and that KeyEvent's KeyCode equals
    //  KeyCode.Control, controlIsDown emits the value of that event's
    //  'controlDown' boolean value
    EventStream<Boolean> controlIsDown = keyPressedOrReleased.filterMap({it.getCode() == KeyCode.CONTROL}, {it.controlDown})
    controlIsDown.subscribe({ println "ControlIsDown EventStream: Is Control pressed? $it"})


    // Read: whenever a Mouse_Clicked is handled by Scene, clicks will emit that MouseEvent
    EventStream<MouseEvent> clicks = EventStreams.eventsOf(scene, MouseEvent.MOUSE_CLICKED)

    SimpleBooleanProperty specialHover = new SimpleBooleanProperty(false)

    clicks.subscribe({
        if (specialHover.get()) {
            specialHover.set(false)
        } else {
            specialHover.set(true)
        }
    })

    // Read: whenever specialHover's value changes, emit only the new boolean value
    //   if it's not null
    EventStream<Boolean> specialHoverNotifier = EventStreams.nonNullValuesOf(specialHover)
    specialHoverNotifier.subscribe({ println "Special Hover Notifier: SpecialHover is now: " + specialHover.get() })

    // Read: whenever r's hover value changes, emit only the new boolean value if it's not null
    EventStream<Boolean> hoverChanges = EventStreams.nonNullValuesOf(r.hoverProperty())

    // Read:
    //   if specialHover's value is "true," then emit hoverChanges' boolean values
    //   if specialHover's value is "false," then do not emit anything
    EventStream<Boolean> specialHoverChanges = hoverChanges.conditionOn(specialHover)
    specialHoverChanges.subscribe({ Boolean specHover ->
        if (specHover) {
            r.setFill(Color.GREEN)
        } else {
            r.setFill(Color.ROSYBROWN)
        }
    })

    // create a circle and set its initial location in pane
    Circle c = new Circle(35)
    pane.getChildren().add(c)
    c.relocate(20, 50)

    // allow the user to control the layout of c by using "left, right, up, down" arrow keys
    int constant = 20
    anyKeyPressed.filter({ it.code == KeyCode.RIGHT}).subscribe({
        c.setCenterX(c.centerX + constant)
    })
    anyKeyPressed.filter({it.code == KeyCode.LEFT}).subscribe({
        c.setCenterX(c.centerX - constant)
    })
    anyKeyPressed.filter({it.code == KeyCode.DOWN}).subscribe({
        c.setCenterY(c.centerY + constant)
    })
    anyKeyPressed.filter({it.code == KeyCode.UP}).subscribe({
        c.setCenterY(c.centerY - constant)
    })

    // Read: whenever C's centerX value changes, do the following code
    // (no assignment into an EventStream variable necessary)
    EventStreams.changesOf(c.centerXProperty()).subscribe({
        println "C's centerX value changed from " + it.oldValue + " to " + it.newValue
    })
    // Read: FOR ONLY "count" TIMES, do the following code when C's centerY value changes
    int count = 5
    EventStreams.changesOf(c.centerYProperty()).subscribeFor(count, {
        println "C's centerY value changed from " + it.oldValue + " to " + it.newValue
        count--
        if (count != 0) {
            println "This subscriber will only print this message " + count + " more times!"
        } else {
            println "This is the last time this subscriber will print this message!" + System.lineSeparator() +
                    "No more notifications beyond this point!"
        }
    })
    EventStreams.nonNullValuesOf(c.sceneProperty()).subscribeForOne({
        println "C's sceneProperty value changed, and this message will only display once!"
    })
}
````