## Motivation

The chunked handler was originally created to work around a Memcached limitation that no longer exists in the latest few versions (above ~1.4.30 or so). Understanding the motivation for this handler requires a cursory explanation of the way Memcached allocated memory before the change and some understanding of how Netflix creates personalized experiences.

The way Memcached allocates memory is in size classes (slabs). Each of these slabs increases in size by a percentage, which is 25% by default. These slabs are expanded by allocating a new page of memory, which is segmented by the slab size for new data. In older versions of Memcached, these pages, once allocated to a slab, were never removed from that slab.

Internally at Netflix, there are large batch jobs that run to compute personalized experiences for every single one of our members. Their output goes into the EVCache system which used to be just Memcached. Normally the output for these jobs are fairly consistent in size or change very slowly over time with other factors.

This was ok until, of course, something drastically changed with the data size output of one of the batch jobs. Suddenly, nearly all data that was being written was also being evicted even though it appeared we had tons of free memory on the cache boxes. This is because the data size had changed enough overnight such that it was being written to a different slab. This would be OK if we had unlimited memory, but unfortunately the slab it was previously writing to took up nearly all of the available memory. Once the new slab had used as much memory as it could (maybe 10% of what it needed) it started consistently evicting an item for each new one written. This meant that for that personalization job only 10% of the output was kept. This was a huge waste of time and resources.

In order to avoid this problem happening in the future, we decided to alter the way the data was stored in Memcached to avoid what we called the "slab migration" problem. The data would be separated into chunks of a fixed size (including padding on the last chunk) and written into the cache along with a metadata key to be able to retrieve the data again. This creates a much more complex interaction with the cache and slows down the access but provides a guarantee that we will not experience data loss because of a change in data size.

At first, the [EVCache client](https://github.com/Netflix/EVCache) was modified to allow a mode where the data was chunked, which provided this type of interaction at a distance. Overall this was fine, but left a little bit to be desired in terms of encapsulation of logic. Out of this problem, Rend was born to act as a server-side Memcached proxy to perform data chunking. In the first iterations there was a concept of chunked data, and as the system "grew up" and became more clearly delineated, the chunked handler was extracted from the early mess of code to contain this chunking logic.

Of course, we were working on the problem from multiple angles, so Memcached actually received a large patch (where we consulted with dormando, the maintainer) that mitigated this type of slab migration problem by allowing pages to more freely move between slabs. This created a free list of pages and allowed Memcached to move items around within a slab to compact it to free pages as well. Now Memcached reacts much better than it did before. This doesn't *completely* obviate the need for a chunked handler because the system is inherently reactive. If you write too fast into a new, smaller slab it could still evict data, but this is now a much harder problem to experience.

## How it works

The chunking handler operates on groups of keys in the backing storage that appear as a single unit to the outside world. Every piece of data written includes a metadata key and one or more chunks of data, all of which are at a specific size. The size, as of now, is hardcoded for the data to fit into slab 12. This is a little over 1kB per chunk.

For example, in the images below there is an input datum and the final written output data into the backing cache. The input (in this example) is 4.6kB of data to be set. Let's assume the key in this example is simply `key`.

[[images/rend_chunked_data_format_input.png|alt=Rend chunked data format - input]]

The output from the chunked handler into the backing storage (Memcached) is a set of 6 items. The first is the metadata key, written as `key_meta`. This contains the original length and flags, the number of chunks stored, the size of each chunk, the inert time, and the expiration time along with a randomly generated token for lightweight verification of data.

```go
type metadata struct {
	Length    uint32
	OrigFlags uint32
	NumChunks uint32
	ChunkSize uint32
	Instime   uint32
	Exptime   uint32
	Token     [tokenSize]byte
}
```

After that are all of the data chunks to be written. The chunk keys are formed by combining the original key with a suffix `-XXXX` for the chunk number. E.g. in this instance they would be `key-0` through `key-4`. The last chunk in the set is always padded to be the same chunk size as the others. Without this, we could still have the same slab migration problems if all of the data increased in size slightly because the chunks would be in a lower slab. If we are missing a single chunk, the whole datum is irretrievable, so the last chunks must be padded as well.

[[images/rend_chunked_data_format_written.png|alt=Rend chunked data format - written]]

Within each chunk, there is first a randomly generated token (the same as is stored in the metadata) that is used to check data integrity on reads. This token is prepended to each data chunk's value.

## Operations

The handler implements the `handlers.Handler` interface and thus performs the following operations:

* Set
* Add
* Replace
* Append
* Prepend
* Get
* GetE
* GAT
* Delete
* Touch


### Set, Add, Replace

The set, add, and replace operations all work in the same way. First, a metadata value is created and sent to the backing store as a set, add, or replace operation. If the add or replace fails, those two paths will exit early and avoid the next pieces of work. Subsequently, the chunked data is written to each chunk key in order. This is done more easily by a special chunking reader that ensures each chunk is the same length including padding in the last chunk.

### Get, GetE

Get and GetE both need to fulfill the contract of the Handler interface by providing an asynchronous interface to send back one item at a time. Both implementations are the same except when finally returning. GetE includes the expiration time, Get does not. In order to retrieve the data, the metadata is read first to understand the shape of the data. After that, each chunk is pulled into an intermediate buffer and rebuilt. Once the data is fully assembled it is shipped off to the channel receiver. If at any point of this process one of the pieces is missing, the whole key is returned as a miss.

### Get and Touch (GAT)

The get-and-touch operation functions much the same way as the Get operation, except each operation to Memcached is a get-and-touch instead of a Get.

### Delete and Touch

Both delete and touch need to operate on the metadata and all of the chunks to be successful, but they do so in opposite orders.

Delete will first delete the metadata key to make it "invisible" and then delete the data chunks. This makes the effect of the delete immediate to other connections while it takes time to clean up all of the data.

Touch will first touch all of the data chunks and then touch the metadata key just in case the data is very nearly about to be expired. If it expired in the middle of the operation, then the metadata would still exist but the data would be broken. By touching the metadata last it guarantees that all the chunks are still around.