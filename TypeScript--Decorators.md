Decorators require ts1.5
## Property Decorator
Example:
```
function PropertyDecorator(
    target: Object, // The prototype of the class
    propertyKey: string | symbol // The name of the property
    ) {
    console.log("PropertyDecorator called on: ", target, propertyKey);
}

class PropertyDecoratorExample {
    @PropertyDecorator
    name: string;
}

```
`console:   PropertyDecorator called on:  {} name`

实例：
```

function formatUtilServlet(target: any, propertyKey: string) {
  target[propertyKey] = {
    server: ServerletKey.LBServletUtil, method: getMethodName(propertyKey)
  }
}

class ServletUtilKey {
  @formatUtilServlet static GetCurrentTimeMillis: UMethod;
}

```
## Method Decorator
```
function MethodDecorator(
    target: Object, // The prototype of the class
    propertyKey: string, // The name of the method
    descriptor: TypedPropertyDescriptor<any>
    ) {
    console.log("MethodDecorator called on: ", target, propertyKey, descriptor);
}

class MethodDecoratorExample {
    @MethodDecorator
    method() {
    }
}
```
```
MethodDecorator called on:  { method: [Function] } method { value: [Function],
  writable: true,
  enumerable: true,
  configurable: true }
```

## Class Decorator
### No parameters:
```
function ClassDecorator(
    target: Function // The class the decorator is declared on
    ) {
    console.log("ClassDecorator called on: ", target);
}

@ClassDecorator
class ClassDecoratorExample {
}
```
```
ClassDecorator called on:  function ClassDecoratorExample() {
 }
```
### With parameters:
```
function ClassDecoratorParams(param1: number, param2: string) {
    return function(
        target: Function // The class the decorator is declared on
        ) {
        console.log("ClassDecoratorParams(" + param1 + ", '" + param2 + "') called on: ", target);
    }
}

@ClassDecoratorParams(1, "a")
@ClassDecoratorParams(2, "b")
class ClassDecoratorParamsExample {
}
```
```
ClassDecoratorParams(2, 'b') called on:  function ClassDecoratorParamsExample() {
 }
ClassDecoratorParams(1, 'a') called on:  function ClassDecoratorParamsExample() {
 }
```
实例：
```
function initServer(server?: string) {
  return function(
    target: Function // The class the decorator is declared on
  ) {
    if (server)
      config.SERVER_URL = server;
    else
      config.SERVER_URL = `${util.getServerUrl()}servlet/`;
  }
}

```