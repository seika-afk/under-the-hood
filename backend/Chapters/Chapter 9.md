
# Caching

Caching is **keeping a subset of some data**

we keep a **subset** (not the whole data, a subset) of that data, **depending on the uses of the data, the frequency of uses, the probability of the next use, time, etc.**: depending on a lot of parameters, we keep that subset in a **location which is faster to access**


- caching is more expensive
	- typically stored in RAM
- cache capacity is limited
- caching everything defeats the purpose


### Params ; governing what to cache

- Frequency of use
- Recency 
- probability of next use
- cost of recomputation
- Data volatility


Google uses "distributed caching system" spread over the world

![[Pasted image 20261216141536.png]]


" cache hit" | "cache miss"

Netflix uses CDN 

**CDN (Content Delivery Network)**: A globally distributed network of servers that caches and delivers content from locations geographically closer to the end user. Netflix has its own CDN (called Open Connect). Other CDN providers include Cloudflare, Akamai, Fastly, AWS CloudFront.

**Edge Location / Edge Server / Edge Computing**: Any time you see the word “edge” in infrastructure contexts, it basically means a server that is closest to the user instead of a centralised or originating server. The “edge” is the edge of the network, close to the end users.

**PoP (Point of Presence)**: A PoP is just a fancy term that basically means a particular region where there are multiple edge servers. A collection of multiple edge servers concentrated in a particular region is called a PoP. For example, Netflix might have a PoP in Mumbai consisting of 10-20 edge servers.

- **Originating Server**: The master/primary server where the actual canonical data lives. The edge servers get their content from here, cache it locally, and serve users from their own copy.\

- **TTL (Time to Live)**: A duration configured on cached content, after which it is considered stale. When TTL expires, the edge server must re-fetch the content from the originating server to get a fresh copy. Companies set a “fair duration”, this content should only be cached for the next few hours because after that it might have a new version

# Levels of Caching

![[Pasted image 20261217123526.png]]

### Network Layer caching 

 >  CDN and DNS
 
 ##### CDN :
- Cachee content on servers geographically closer to the end user
- ![[Pasted image 20261217123655.png]]

#### DNS Caching
- DNS (Domain Name System) translates human-readable domain names (like `example.com`) into IP addresses that browsers use to connect to servers. This resolution process, without caching, is **deeply recursive and slow**.
![[Pasted image 20261217123749.png]]

## Hardware LEvel Caching

CPU cache hierarchy
L1,L2,L3
![[Pasted image 20261217123841.png]]

## RAM vs DISK

#### How Hard Disk Storage Works

In a traditional hard disk drive (HDD), there is some kind of **mechanical head** which revolves around the disk. When you want to read data, the disk spins, the head moves to the right track, and it _physically finds_ the data. It is a **mechanical operation**. Think about it, a literal physical arm has to move to a location on a spinning platter. This mechanical movement takes time, milliseconds, which in computing terms is an eternity.

#### How RAM Works

Random Access Memory is fundamentally different. It has a bunch of capacitors and transistors, and through the use of **electrical signals** combined with **direct address-based access**, it can access any location in memory with a single electrical signal. There is no physical movement, no seeking, no spinning. The data is accessed by sending an electrical signal to a specific memory address, and that happens at near the speed of electricity itself.

This is also why it’s called Random Access Memory, it does _not matter from what direction you try to access the data_. The speed and the time is almost constant regardless of where in the memory the data sits. Whether you access address `0x0001` or address `0xFFFF`, the time to retrieve is essentially the same. This property is called **O(1) access time** in data structures terminology.


### How Redis Handles Persistence

Redis uses two primary mechanisms to ensure data isn’t lost when the process restarts:

- **RDB (Redis Database) Snapshots**: At configured intervals (e.g. every 5 minutes, or when N writes have occurred), Redis forks the process and writes the full in-memory dataset to a binary `.rdb` file on disk. On startup, Redis loads this file back into memory. Fast to restart, but you might lose up to N minutes of data.
- **AOF (Append-Only File)**: Every write operation is logged to an append-only file on disk. On restart, Redis replays all these operations to reconstruct the in-memory state. Near-zero data loss, but slower to restart and the file grows larger over time (Redis periodically compacts it via a background _rewrite_ process).

# CACHING STRATEGIES

### 1 - Strategy 1

 Lazy caching 
 Cache is populated only when data is first requested. Proactive pre-filling is not done.
![[Pasted image 20261217124814.png]]

**Characteristics of Lazy Caching:**

- Cache is only populated when data is actually requested, no wasted pre-filling
- First request for any data always results in a cache miss (slightly higher latency for first user)
- Stale data risk, if underlying DB changes, cached value can be outdated until TTL expires or manual invalidation
- Simple to implement and very common in practice
### Strategy 2

Every write to the database is simultaneously written to the cache. Cache is always fresh.

Every time a write operation (POST, PUT, PATCH) changes data in the database, the same change is **simultaneously applied to the cache** within the same API call execution flow

![[Pasted image 20261217124909.png]]


# Eviction 

RAM,limited in capacity compared to secondary storage

1. LRU 
	1. **Least Recently Used.** The algorithm checks which pieces of data were _least recently accessed_. It keeps track of when was the last time a particular key was accessed
2. LFU 
	1. **Least Frequently Used.** Instead of tracking _when_ a key was last accessed, LFU tracks _how many times total_ each key has been accessed. The key with the lowest access count gets evicted
_When to use:_ LFU works better than LRU when your application has a stable set of “hot” items that are always popular (like a product catalogue where the top 100 products get 80% of the traffic). LRU might evict a hot item that just happened to not be accessed in the last minute, whereas LFU would keep it because of its high long-term frequency.\


![[Pasted image 20261218150627.png]]





