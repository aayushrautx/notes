# LinkedList — Interview Revision Notes

**Java | Collections Framework | Medium**

## 1. What is LinkedList?

- Doubly Linked List implementation of `List` and `Deque`.
- Each node contains:
  - `prev` → Previous node
  - `item` → Data
  - `next` → Next node
- No backing array; nodes are separately allocated in heap.
- Maintains insertion order.
- Allows duplicates and null values.
- Not synchronized (not thread-safe).

**Implements:** `List`, `Deque`, `Queue`, `Cloneable`, `Serializable`.

## 2. Internal Structure

```java
private static class Node<E> {
    E item;
    Node<E> next;
    Node<E> prev;
}
```

- Maintains `first`, `last`, and `size`.
- No capacity concept.
- Each insertion creates a new Node object.

## 3. How Operations Work

| Operation | Complexity | Reason |
|---|---|---|
| `get(index)` | O(n) | Traverse nodes |
| `add(element)` | O(1) | Insert at tail |
| `add(index, e)` | O(n) | Find position + insert |
| `remove(index)` | O(n) | Find node + unlink |
| `removeFirst()` | O(1) | Remove head |
| `removeLast()` | O(1) | Remove tail |
| `contains()` | O(n) | Linear search |
| `size()` | O(1) | Maintained field |

**Important internal optimizations:**

- `get(index)` traverses from whichever end is closer.
- Insertion/removal at a known node requires only pointer updates.
- No element shifting like ArrayList.

## 4. LinkedList vs ArrayList

| Feature | ArrayList | LinkedList |
|---|---|---|
| Internal structure | Dynamic array | Doubly linked nodes |
| `get(index)` | O(1) | O(n) |
| Add at end | O(1)* | O(1) |
| Add at beginning | O(n) | O(1) |
| Remove middle | O(n) | O(n) |
| Memory overhead | Low | High |
| Cache locality | Excellent | Poor |
| RandomAccess | Yes | No |
| Deque support | No | Yes |

*ArrayList insertion at end is amortized O(1).

**Why is ArrayList usually faster?**

- Better cache locality.
- Contiguous array storage.
- CPU cache prefetching.
- `System.arraycopy()` performs efficient bulk copying.
- LinkedList requires additional node allocations and pointer traversal.

## 5. Deque Operations

LinkedList implements `Deque` (Double Ended Queue).

| Method | Purpose |
|---|---|
| `addFirst(e)` | Insert at beginning |
| `addLast(e)` | Insert at end |
| `removeFirst()` | Remove first |
| `removeLast()` | Remove last |
| `peekFirst()` | Read first |
| `peekLast()` | Read last |
| `push(e)` | Insert at beginning |
| `pop()` | Remove first |
| `offer(e)` | Insert at end |
| `poll()` | Remove first |
| `peek()` | Read first |

All head/tail operations: **O(1)**.

- Queue → FIFO (`offer`, `poll`, `peek`)
- Stack → LIFO (`push`, `pop`, `peek`)

**Interview point:** Prefer `ArrayDeque` over LinkedList for typical Stack and Queue implementations.

## 6. ListIterator — Important Advantage

```java
ListIterator<String> iterator = list.listIterator();

while (iterator.hasNext()) {
    if (shouldRemove(iterator.next())) {
        iterator.remove();
    }
}
```

- Supports forward and backward traversal.
- `add()`, `remove()`, and `set()` supported.
- Insertion/removal at the current iterator position: O(1) for LinkedList.

**Important:** Finding the position still takes O(n). The O(1) advantage applies once the iterator is positioned.

## 7. Important Interview Concepts

**1. LinkedList is doubly linked.**

Each node maintains `prev` and `next` references.

**2. Why is get(index) slow?**

It must traverse nodes instead of accessing an array directly.

**3. Why is LinkedList memory-intensive?**

Each node stores data and two additional references, increasing memory usage.

**4. What is Fail-Fast?**

- Uses `modCount` to track structural modifications.
- Iterator checks for unexpected modifications.
- Can throw `ConcurrentModificationException`.

**5. Why avoid get(i) inside a loop?**

```java
for (int i = 0; i < list.size(); i++) {
    list.get(i);
}
```

Repeated traversal results in O(n²) complexity.

Use an iterator or enhanced for-loop instead.

**6. Is LinkedList thread-safe?**

No. Options include:
- `Collections.synchronizedList()`
- `ConcurrentLinkedDeque` (for Deque operations)

**7. Does LinkedList allow null?**

Yes, multiple null elements are allowed.

## 8. When to Use LinkedList?

- Frequent insertion/removal at the beginning or end.
- Frequent modifications using an already-positioned iterator.
- When Deque operations are required alongside List functionality.

For most general-purpose List operations, prefer ArrayList.

## 9. Quick Interview Answer 🎤

"LinkedList is a doubly linked list implementation of List and Deque. Each node contains previous, next, and data references. Insertion and deletion at the head or tail take O(1), but accessing elements by index takes O(n) because traversal is required. Unlike ArrayList, it doesn't provide random access and has higher memory overhead. For most List operations, ArrayList is preferred due to better cache locality. For Stack and Queue operations, ArrayDeque is generally a better choice."

---

**Related Topics:** ArrayList | ArrayDeque | Queue | Stack | Collections Framework
