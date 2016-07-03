The united framework bring you a background structure to build your game. We build the framework code to be efficient and type safe. We are targeting a framework capable of controlling it's execution environment to be sure that all parts of the game is under control.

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

## How declare one of these collections ? 

```ts
const mySet : United.Collections.Set<string> = new United.Collections.Set(["mdr","xd","lol"]); 
mySet.has("xd") // true
```

## Immutables

We work on collections that can be immutables. Immutables collections are like constante variables, you can declare it with a initial value/values but you can update it after that. Right now you can make it with the freeze methode : 

```ts
mySet.freeze(); 
```

# 1.2 Core 

The most important part of the framework is the Engine. You need to know how work the framework ( take the following schema to understand how he work together with addons, scenes & chunks).

- Engine
- Addons
- Behavior 
- Timer & Clock (Addons)
- Scanner
- Font & Tree

# 1.3 Addons

- Audio 
- StackControls 
- Shortcut (Input & Mouse) 

# Roadmap 

- Better collections
- Engine & Chunk work together to the same goal.
- Astar addon
- Camera addon (2D, 3D, Animated...) 
- HTML5 UI Addon (Vanilla integration) 
- Vector UI Addon (Button,Container,Input, CSS Like editing...) 
- Area (Multiple area, multiple form : Circle,Rectangle ...) for 2D / 3D.

Your addon ? (pull request) ! 