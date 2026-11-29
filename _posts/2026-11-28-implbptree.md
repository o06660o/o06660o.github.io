---
layout: post
title: "记录一次让 LLM 写 B+ tree"
date: 2026-11-29 +0800
modified_date: 2026-11-29 +0800
---

模型 GPT 6.2-sol xhigh, 用的 PRO 号池, 测了个鹧鸪骑自行车应该没降智. 提示词是朴素的
"用 rust 给一个 B+ tree 的参考实现". 让我们先看看 LLM 给出的结构体定义,

```rust
type NodeId = usize;
struct Child<K> {
    min_key: K,
    id: NodeId,
}
enum Node<K, V> {
    Leaf {
        entries: Vec<(K, V)>,
        next: Option<NodeId>,
    },
    Internal(Vec<Child<K>>),
}
pub struct BPlusTree<K, V> {
    nodes: Vec<Option<Node<K, V>>>,
    free: Vec<NodeId>,
    root: NodeId,
    capacity: usize,
    len: usize,
}
```

Rust std 没有给 B+ tree 的实现, 但是有 B tree 的, 可以看下标准库是怎么定义的,

```rust
const B: usize = 6;
pub(super) const CAPACITY: usize = 2 * B - 1;
struct LeafNode<K, V> {
    parent: Option<NonNull<InternalNode<K, V>>>,
    parent_idx: MaybeUninit<u16>,
    len: u16,
    keys: [MaybeUninit<K>; CAPACITY],
    vals: [MaybeUninit<V>; CAPACITY],
}
```

一比较就发现我们 `entries` 字段的定义存在两个大问题:
1. 我们居然用 `Vec` 来存 `Node` 里面的数据. 那我们每次分配一个节点就会额外多一次小对象分配.
2. 我们把 `(K, V)` 打包存, 而不是 `K`, `V` 分开存两列. 这对缓存并不友好, 相邻索引之间塞了个数据字段
   `V`, 局部性就烂了.

---

试着迭代一轮, 提示词为 "字段定义有问题, 关注 `Vec<(K, V)>`, 一个问题在 `Vec` 另一个在 `(K, V)`",
出了一个很搞笑的

```rust
type NodeId = usize;
struct Child<K> {
    min: K,
    id: NodeId,
}
struct Leaf {
    offset: usize,
    len: usize,
    next: Option<NodeId>,
}
struct LeafStorage<K, V> {
    keys: Vec<Option<K>>,
    values: Vec<Option<V>>,
    free: Vec<usize>,
    slots_per_leaf: usize,
}
enum Node<K> {
    Leaf(Leaf),
    Internal(Vec<Child<K>>),
}
```

不指出问题居然意识不到吗, 往回走一步, 这次提示词
"节点数据不应该用 `Vec` 而是定长数组, `(K, V)` 聚合也不对, 应该分开两个数组", 结果如何?

```rust
type NodeId = usize;
struct Slots<K, V, const N: usize> {
    keys: [Option<K>; N],
    values: [Option<V>; N],
    len: usize,
}
enum Node<K, V, const N: usize> {
    Leaf {
        entries: Slots<K, V, N>,
        next: Option<NodeId>,
    },
    Internal(Slots<K, NodeId, N>),
}
```

我依旧能给出两个问题:
1. Internal 怎么也给带上 values 了, 哪怕全是 None 不也是非常浪费吗.
2. 字段是 `Option<K>`, 这依旧是缓存不友好的, 比如 `Option<i32>` 是 8byte 而非 4byte,
   标准库 `MaybeUninit<K>` 才合理.

---

再抽一次奖吧, "`Node::Internal` 不需要带 `values`, 另外用 `MaybeUninit<T>` 而不是 `Option<T>`"

```rust
type NodeId = usize;
struct FixedArray<T, const N: usize> {
    slots: [MaybeUninit<T>; N],
    len: usize,
}
struct Leaf<K, V, const N: usize> {
    keys: FixedArray<K, N>,
    values: FixedArray<V, N>,
    next: Option<NodeId>,
}
struct Internal<K, const N: usize> {
    min_keys: FixedArray<K, N>,
    children: FixedArray<NodeId, N>,
}
enum Node<K, V, const N: usize> {
    Leaf(Leaf<K, V, N>),
    Internal(Internal<K, N>),
}
```

我其实认为这个 `len` 字段作为 `usize` 是不合理的, 而且它在 `Node::Leaf` 的时候还会被重复多存一次.
不过我们这里有个更大的问题, 这个是 B+ tree 会遇上而 B tree 不用管的:

`size_of::<Leaf<K, V, N>>()` 与 `size_of::<Internal<K, V, N>>()` 是不同的, 而且差距不小.
这样我们每分配一个 `Node::Leaf` 都会带来内存浪费. 两种节点应该用不同的 order 才对.

---

对话了三轮, 还没看具体实现, 光是字段定义就不行. 我本来还想给它加细粒度锁,
让整个数据结构支持安全并发. 不过这边就实现基础功能就让我有点力竭了.
