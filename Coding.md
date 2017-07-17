## Types
Since typing is one of the tricks of TypeScript, use it whenever you can (avoid typing with `any`, unless it's the only way). Always create the appropriated structure to use objects (i.e. create classes and interfaces if necessary), the location of these structure still has to be decided. When the use of a native resource is necessary create a definition file `.d.ts` and a module to it.

## Components
All the component related files must be in the same folder (with the component name), except if it is on shared module*. Every component must have 3 basic files:
* template - the skeleton (i.e. `<name>.component.html`)
* style - the visual configuration (i.e. `<name>.component.css`)
* component - the definition and/or behavior (i.e. `<name>.component.ts`)

Beyond that you can have:
* service - the intensive logic place (i.e. `<name>.service.ts`)

\* If something can be utilized in more than one place consider moving into the shared module.

## Services
Generally the services will be used to make the external communication (i.e. requests for an web api) or deal with a logic that is shared between components.

## OnInit - ngOnInit
On Angular we have the [OnInit](https://angular.io/api/core/OnInit) interface that represents the begin of component life cycle and is called after the data-bound has initialized. Some say that is a good practice ever implement this interface, regardless of whether it's necessary or not. The behavior of this method may be misunderstood and using this to initialize component fields and default values, we prefer to implement the lifecycle interfaces([OnInit](https://angular.io/api/core/OnInit), [OnChanges](https://angular.io/api/core/OnChanges), [OnDestroy](https://angular.io/api/core/OnDestroy)) only when it's necessary and give the initialization responsibility to `constructor`, leaving the `ngOnInit` to component and angular related stuff only.

##  Dependency Injection syntax
```typescript
export class Component {
    constructor(private service: GenericService) {}
}
```
The above example is valid and compilable, but causes a certain amount of pollution in the constructor's declaration. The following structure should be used instead:
```typescript
export class Component {
    private service: GenericService;
    
    constructor(service: GenericService) {
        this.service = service;
    }
```
This way the attribute declaration and its assignment do not mix with each other and it provides a much cleaner `constructor` declaration.