### *Scope Presenter Interactor Router*

App architecture utilizing [`Lifecycle`](https://github.com/ashare80/LifecycleKit/tree/master/Sources/Lifecycle) to create a scoped business logic tree independent of the view hierarchy.

| | |
|-|-|
| [**Presenter**](https://github.com/ashare80/LifecycleKit/blob/master/Sources/SPIR/Presenter.swift) | [`ViewLifecycleOwner`](https://github.com/ashare80/LifecycleKit/blob/master/Sources/Lifecycle/View/ViewLifecycleOwner.swift) that provides a `View` to the parent scope and can be referenced as an `ObservableObject` by the returned view. |
| [**Interactor**](https://github.com/ashare80/LifecycleKit/blob/master/Sources/SPIR/Interactor.swift) | [`LifecycleOwner`](https://github.com/ashare80/LifecycleKit/blob/master/Sources/Lifecycle/LifecycleOwner.swift) that contains business logic and optionally a strong reference to a Router and Presenter. |
| [**Router**](https://github.com/ashare80/LifecycleKit/blob/master/Sources/SPIR/Router.swift) | [`LifecycleDependent`](https://github.com/ashare80/LifecycleKit/blob/master/Sources/Lifecycle/LifecycleDependent.swift) that encapsulates and generalizes routing logic between scopes. |

## What are the main difference between SPIR and RIBs?

- `Router` is optional because the `ScopeLifecycle` is owned by the `Interactor` which manages both lifecycle state and attaching child scopes. 
- `Router` does not have a circular reference to an `Interactor` and instead instantiates with the shared `ScopeLifecycle` as a `LifecycleDependent` enabling it to also conform to `LifecycleOwnerRouting`.
- `Worker` is no longer needed since an `Interactor` can encapsulate business logic as a child of another `Interactor`.
- `Presenter` `Interactor` and `Router` logic can live in one `PresentableInteractor` to start and refactor as you scale up.
- `Builder` classes are provided as a convenience for type erasure without requiring subclassing keeping leaf scopes lightweight.
