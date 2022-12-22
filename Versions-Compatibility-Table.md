### Aurelia-Slickgrid and [Slickgrid-Universal](https://github.com/ghiscoding/slickgrid-universal)

Whenever you want to update your Aurelia-Slickgrid, you should also **always** update any Slickgrid-Universal package you might have at the same time as your Aurelia-Slickgrid and you should be fine. If you have problem, below is a list of compatible versions.

#### Why do Aurelia-Slickgrid and Slickgrid-Universal versions go hand in hand?
I believe the biggest reason is because Aurelia-Slickgrid extends (`GridOption`) interface from Slickgrid-Universal and TypeScript seems to be detecting invalid types and throwing a bunch of errors when they're not updated the same day, I never figured out why.

| Aurelia-Slickgrid | Slickgrid-Universal |
|-----------------|---------------------|
|  5.2.1          | [2.2.1](https://github.com/ghiscoding/slickgrid-universal/releases/tag/v2.2.1) |
|  5.1.3          | [2.1.3](https://github.com/ghiscoding/slickgrid-universal/releases/tag/v2.1.3) |
|  5.1.0          | [2.1.0](https://github.com/ghiscoding/slickgrid-universal/releases/tag/v2.1.0) |
|  5.0.0          | [2.0.0](https://github.com/ghiscoding/slickgrid-universal/releases/tag/v2.0.0) |
|  4.3.0          | [1.4.0](https://github.com/ghiscoding/slickgrid-universal/releases/tag/v1.4.0) |
|  4.2.4          | [1.3.7](https://github.com/ghiscoding/slickgrid-universal/releases/tag/v1.3.7) |
|  4.1.3          | [1.2.6](https://github.com/ghiscoding/slickgrid-universal/releases/tag/v1.2.6) |
|  4.0.0          | [1.1.1](https://github.com/ghiscoding/slickgrid-universal/releases/tag/v1.1.1) |
|  3.12.0         | [0.19.2](https://github.com/ghiscoding/slickgrid-universal/releases/tag/v0.19.2) |
