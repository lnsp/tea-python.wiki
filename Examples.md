These are some examples to help imagine complete apps written in Tea.

```
import std.io; // shortened to 'io', imports are done at runtime

func sayHello(name: string) { // explicit defined types, static typing
    println("hello", name);
}

func main() {
    print("please enter your name: ");
    var name = io.readLine(); // types can be omitted
    sayHello(name);
}
```