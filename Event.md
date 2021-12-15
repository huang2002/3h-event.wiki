# Event

```ts
type EventName = string | symbol;

interface EventDescription<NameType extends EventName, DataType> {
    name: NameType;
    data: DataType;
    /**
     * @default false
     */
    stoppable?: boolean;
    /**
     * @default false
     */
    cancelable?: boolean;
}

type EventInitializer<NameType extends EventName, DataType> = (timeStamp: number) => EventDescription<NameType, DataType>;

type EventInit<NameType extends EventName, DataType> = EventDescription<NameType, DataType> | EventInitializer<NameType, DataType>;

class Event<NameType extends EventName = EventName, DataType = unknown> {

    static timeGetter: () => number;

    constructor(init: EventInit<NameType, DataType>);

    readonly name: NameType;
    readonly timeStamp: number;
    readonly data: DataType;
    readonly stoppable: boolean;
    readonly cancelable: boolean;

    get stopped(): boolean;

    get canceled(): boolean;

    stop(): void;

    cancel(): void;
}
```
