## Advantages of Dependency Injection
* DI allows a client the flexibility of being configurable. Only client's behavior is fixed.

* Testing can be performed using mock objects.

* Loosely couple architecture.

* DI advantages of high cohesion are:

* Reduced module complexity

* Increased system maintainability, because logic changes in the domain affect fewer modules.

* Increased module reusability.

* DI does not require any changes in code behavior it can be applied to legacy code as refactoring.

* DI allows a client to remove all knowledge of a concrete implementation that needs to use. It is more reusable, more testable, more readable code.

* DI makes it possible to eliminate, or at least reduce unnecessary dependencies.

* DI allows concurrent or independent development.

* DI decreases coupling between a class and its dependency.

## Disadvantages of Dependency Injection
* DI creates clients that demand configure details supplied by construction code.

* DI can make code difficult to trace because it separates behavior from construction; this means developers refer to more files to follow how a system performs.

* DI can cause an explosion of types, especially in languages that have explicit interface types like C# and Java.

* DI can encourage dependence on DI framework.

* Tight coupling :

* A change in only one module usually forces a ripple effect of changes in other modules.




# Customizing beans using a BeanPostProcessor
The BeanPostProcessor interface defines callback methods that you can implement to provide your own (or override the container's default) instantiation logic, dependency-resolution logic, and so forth. If you want to implement some custom logic after the Spring container finishes instantiating, configuring, and initializing a bean, you can plug in one or more BeanPostProcessor implementations.

You can configure multiple BeanPostProcessor instances, and you can control the order in which these BeanPostProcessors execute by setting the order property. You can set this property only if the BeanPostProcessor implements the Ordered interface; if you write your own BeanPostProcessor you should consider implementing the Ordered interface too.