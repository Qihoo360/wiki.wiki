### leveldb code review again

1. leveldb 一般用继承的时候只有接口继承, 比如DB 和 DBImpl, Comparator 和 BytewiseComparatorImpl 的关系, 然后同时会提供一个函数创建这些类别, 比如

   extern const Comparator* BytewiseComparator();

   返回一个BytewiseComparator() 给.h 文件对外暴露出去

   基本上所有的include 下面都是提供接口继承的方式来使用, 然后在.h 文件提供创建接口

2. 对比block_builder.h 和 table_builder.h 可以发现, block_builder 并没有使用Pimpl 的形式来做, 因为block_builder.h 是给内部自己使用的, 而table_builder.h 是给外部使用的. 可以看到BlockBuilder 所有的函数都不需要virtual, 因为已经能够确认这些函数是给自己使用的

3. 在DB 里面的GetSnapshot() 确实返回就是类里面的一个成员变量的指针, 

     virtual const Snapshot* GetSnapshot() = 0;

   那么这种唯一的做法只能是给返回的指针加 const

4. 关于virtual 的使用

   因为提供的include 文件里面, 大量的都是提供接口继承方式,  所以需要使用virtual 修饰函数, 如果明确知道这个类不会被继承, 那么就不要使用virtual 来修饰函数, 因为毕竟 virtual 是有开销的

5. 如果有一些常量只在某一个.cc 文件里面使用到, 那么可以只在这个.cc 文件里面去定义就可以了比如:

   static const size_t kFilterBaseLg = 11;

   static const int kTargetFileSize = 2 * 1048576;

6. 比如设计在函数内部会申请一个对象, 并且这个对象需要外部去删除, 那么最好在这个头文件的注释里面说明这个对象需要在外部显示的去调用delete


   ```c++
     // Pick level and inputs for a new compaction.
     // Returns NULL if there is no compaction to be done.
     // 这里说明的返回的对象是在heap 上面创建的一个Compaction 对象,
     // 并不是返回类里面的成员变量, 如果是这样的请求,
     // 那么最好写好注释说明需要外部主动的释放申请的这个对象
     // Otherwise returns a pointer to a heap-allocated object that
     // describes the compaction.  Caller should delete the result.
     Compaction* PickCompaction();
     // 同意底下的compactRange 也一样, 返回的是在heap 上面申请的Compaction 对象, 外部函数需要负责删除
     // Return a compaction object for compacting the range [begin,end] in
     // the specified level.  Returns NULL if there is nothing in that
     // level that overlaps the specified range.  Caller should delete
     // the result.
     Compaction* CompactRange(
         int level,
         const InternalKey* begin,
         const InternalKey* end);
     // 基本上leveldb 里面所有的指针都是在类里面进行一个new的操作
     //   Iterator* result = NewMergingIterator(&icmp_, list, num);
     // 然后作为这个函数的返回, 所以这个时候一定是在函数的头里面去声明当这个指针没用的时候, 跟上面的Compaction 对象一样, 需要显示的去删除掉
     // Create an iterator that reads over the compaction inputs for "*c".
     // The caller should delete the iterator when no longer needed.
     Iterator* MakeInputIterator(Compaction* c);


   ```

7. 如果确认某一个对象只可以指向传进来的某一个变量, 并且无法修改变量里面的内容, 那就必须使用

     const Options* const options_;
     TableCache* const table_cache_;

   这里table_cache_的意思是你可以修改table_cache\_ 里面的内容, 但是table_cache\_ 必须是指向的初始化的时候传进来的table_cache

   但是这个table_cache_ 的内容是可以被修改的

8. ​