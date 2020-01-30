### Use Case #1 (typical)
A typical use case is to use the Event Aggregator as a global pub/sub (publish/subscribe). A user would typically send (publish) data (which could be any type of data) with a key identifier which is used as a Singleton Service. 

##### Example
```ts
// Child
import { EventAggregator, Subscription } from 'aurelia-event-aggregator';

@inject(EventAggregator)
export class MyChildExample {
  subscription: Subscription;

  constructor(private ea: EventAggregator) { }

  dispose() {
    this.subscription.dispose();
  }

  save(formData) {
    this.subscription = this.ea.publish('form:saved', formData);
  }
}
```

```ts
// Parent
import { EventAggregator, Subscription } from 'aurelia-event-aggregator';

@inject(EventAggregator)
export class MyChildExample {
  subscription: Subscription;

  constructor(private ea: EventAggregator) { }

  save(formData) {
    this.ea.publish('form:saved', formData);
  }
}
```