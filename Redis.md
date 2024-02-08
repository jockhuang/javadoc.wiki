# Redis vs Memcache
1. Network IO model
1. Memory management
1. Data consistency
1. Storage methods and others

## Network IO model
Memcached employs a multi-threaded, non-blocking IO multiplexing network model. It is divided into a listening main thread and worker sub-threads. The listening thread monitors network connections and accepts requests. Upon accepting a request, it passes the connection descriptor (pipe) to the worker threads for read and writes IO operations. The network layer utilizes the Libevent event library for encapsulation. While the multi-threaded model leverages multiple cores, it introduces challenges like cache coherency and locking issues. For instance, the commonly used "stats" command in Memcached requires locking a global variable for tasks like counting, resulting in performance overhead.

On the other hand, Redis employs a single-threaded IO multiplexing model and has its own simple AeEvent event-handling framework. This framework mainly implements epoll, kqueue, and select. For pure IO operations, the single-threaded model maximizes speed advantages. However, Redis also offers basic computational functionalities like sorting, aggregation, and enumeration. For these operations, the single-threaded model significantly impacts overall throughput because when CPU calculations the entire IO scheduling is blocked.

## Memory management

Memcached utilizes a pre-allocated memory pool approach, managing memory using slabs and chunks of different sizes. Items are stored in suitable chunks based on their size. This method helps reduce the overhead of memory allocation and deallocation, minimizing memory fragmentation. However, it may lead to some degree of space wastage, and when the memory is nearly full, new data may be evicted.

Redis, on the other hand, employs on-the-fly memory allocation to store data and rarely uses free lists or similar techniques to optimize memory allocation. As a result, Redis may experience some level of memory fragmentation. Redis segregates data with expiration time and stores them separately as temporary data. Non-temporary data is never evicted, even if physical memory is insufficient, meaning that swap won't evict any non-temporary data (though it may attempt to evict some temporary data).

## Data consistency

Memcached provides the CAS (Compare and Set) command, which ensures consistency when multiple concurrent operations access the same data. CAS allows clients to specify a value along with the data they want to update. The server checks if the value in memory matches the one provided by the client, and if so, it performs the update. If the value doesn't match, it indicates that another client has modified the data, and the operation fails.

Redis, however, does not provide a specific CAS command. Therefore, it does not inherently guarantee consistency in concurrent access to the same data. Nevertheless, Redis offers transaction functionality through the MULTI/EXEC commands. Clients can wrap a series of commands within a transaction block, and Redis guarantees that the commands within the block will be executed atomically without interruptions from other operations. This ensures the atomicity of the transaction, but it does not provide the same level of consistency as Memcached's CAS command.


## Storage methods and others

Memcached primarily supports simple key-value storage and does not support enumeration, persistence, and replication functionalities. It focuses on providing fast in-memory caching services, suitable for scenarios requiring high-performance caching.

Redis not only supports key/value storage but also offers various data structures such as list, set, sorted set, and hash, making it a more versatile and flexible data storage solution. While Redis provides the KEYS command for enumeration operations, it is not recommended for use in production environments due to its negative impact on performance. To enumerate online data, Redis provides tools that can directly scan its dump files to enumerate all data. Additionally, Redis offers persistence and replication functionalities, making it widely used in more scenarios.


# The Performance of Redis

