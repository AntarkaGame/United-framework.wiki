The section wiki is here to help you to understand how work each part of the core addons. 

# 1.1 Collections

The first step is to build efficient and complete collections ! Right now we still have a lot of work on these collections to be sure they answer to the need and to the performance line.

- List<T> 
- SortedList<T> (comming soon...) 
- Set<T>
- Dictionnary<K,V> (comming soon...) 
- Chunk<I> 
- BinaryHeap<T>
- Queue<T>
- PriorityQueue<T>
- Stack<T>

### How declare one of these collections ? 

```ts
const set: United.Collections.Set<string> = new United.Collections.Set(["mdr","xd"]); 
```

### Immutables

We work on collections that can be immutables. Immutables collections are like constante variables, you can declare it with a initial value/values but you can update it after that. Right now you can make it with the freeze methode : 

```ts
set.freeze(); 
```

# 1.2 Core 

The most important part of the framework is the Engine. You need to know how work the framework ( take the following schema to understand how he work together with addons, scenes & chunks).

- Engine
- Addons [[Documentation](https://github.com/fraxken/United-framework/wiki/Addons)]
- Behavior [[Documentation](https://github.com/fraxken/United-framework/wiki/Behavior)]
- Timer [[Documentation](https://github.com/fraxken/United-framework/wiki/Timer)]
- Scanner [[Documentation](https://github.com/fraxken/United-framework/wiki/Scanner)]
- Tree [[Documentation](https://github.com/fraxken/United-framework/wiki/Tree-API)]
- Font [[Documentation](https://github.com/fraxken/United-framework/wiki/Font-API)]

# 1.3 Addons

- Audio 
- StackControls [[Documentation](https://github.com/fraxken/United-framework/wiki/StackControls)]
- Shortcut (Input & Mouse) 

# Community Addons

# Tutorial