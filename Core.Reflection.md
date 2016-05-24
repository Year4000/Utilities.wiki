Our reflection system uses the proxy pattern plus the enhancements in Java 8 to create a fast reflection system.

Take a look at the unit tests to see how the system works.
- [SignatureLookup](https://github.com/Year4000/Utilities/blob/master/core/src/test/java/net/year4000/utilities/reflection/AbstractSignatureLookupTest.java)
- [Reflection](https://github.com/Year4000/Utilities/blob/master/core/src/test/java/net/year4000/utilities/reflection/ReflectionTest.java)
- [Reflections](https://github.com/Year4000/Utilities/blob/master/core/src/test/java/net/year4000/utilities/reflection/ReflectionsTest.java)

### Proxy Interface
The proxy interface lets us access an object's instance at runtime.
This is allows us to create code for a system that we know is available at runtime but not possible to have at compile time.

Every proxy object has special handling for `$this()`.
It will grab the underlying instance that the proxy is proxing.
We use the return type `Object` for instances that are not known at compile time.
If the instance is known at compile time you may substitute the return type.

This snippet shows how set up a very basic Proxy interface and standard practices
```java
@Proxied("path.to.object")
public interface ProxyObject {
    // standard practice - allow creating proxies of the instance
    static ProxyObject of(Object instance) {
        return Gateways.proxy(ProxyObject.class, instance);
    }

    // standard practice - allow retrieving the proxying instance
    Object $this();
}
```