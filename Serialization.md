# Serialization

When starting and stopping the atelier server, we need to be keep track of various different objects in a character sheet. The process of converting an object to JSON is serialization, and the opposite direction is deserialization. This can be done with the `serialize` and `deserialize` functions.

When storing objects, we only want to serialize certain fields. Other fields, such as calculated character stats, or actions should be ignored. By default, all objects will have every single field serialized. Classes with the `@Property()` decoration will only have fields with that decoration serialized.

Deserialization requires a constructor in order to re-create the javascript object. A constructor can also be passed into `@Property()` to specify how to deserialize the fields of an object.

If a class has a `load` method, it will be run after deserialization. This is so logic for reconstructing the class after the deserialized fields are populated can be run.

Here is an example of serialization with a loaded object.

```typescript
class ExampleClass {
  @Property()
  foo: number = 0; // will be serialized
  bar: number = 0; // will not be serialized

  load() { this.bar = 1; }
}

const obj = new ExampleClass();
obj.load();
const data = serialize(obj) // { foo: 0 }
deserialize(data, ExampleClass) // { foo: 0, bar: 1 }
```

This is an example of serializing an object in an object.

```typescript
class ExampleWrapper {
  @Property(ExampleClass)
  data?: TestClass;
}

const wrapper = new ExampleWrapper();
wrapper.data = obj;
const wrapperData = serialize(wrapper); // {{ foo: 0 }}
deserialize(wrapperData, ExampleWrapper); // {{ foo: 0, bar: 0}}
```

# Subclass Serialization
If we are serializing an abstract object with many implementations, we can keep track of these implementations using `TypeMap`. These objects can be passed into the `@Property` decorator in order to serialize subclasses. When serializing, an additional `_id` field will be added to denote which subclass the serialized object is. Defined classes can be automatically registered to a `TypeMap` if they are placed in the `content` folder and have the `Register` decoration with the corresponding TypeMap.

An example of this can be found in the [Serialization unit tests](https://github.com/ArchonLita/atelier/blob/main/server/src/api/Data.test.ts)