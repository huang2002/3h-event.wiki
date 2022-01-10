# addListeners

```ts
/**
 * Map the given event type to a listener description dict.
 */
type EventListeners<Events extends EventMap> = {
    [Name in keyof Events]: (EventListener<Events[Name]> | ListenerRecord<Events[Name]>);
};

/**
 * Add a few event listeners by providing a dict.
 * (eventName -> listener | listenerRecord)
 * @example
 * ```js
 * HEvent.addListeners(eventEmitter, {
 *     // provide a listener:
 *     foo: fooListener,
 *     // or a listener record:
 *     bar: {
 *         listener: barListener,
 *         once: true,
 *     },
 * });
 * ```
 */
const addListeners: <Events extends EventMap>(target: EventEmitter<Events>, listeners: Partial<EventListeners<Events>>) => void;
```
