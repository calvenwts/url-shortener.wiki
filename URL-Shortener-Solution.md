# URL Shortening Approach

| Identifier Type | Pros | Limitations & Workarounds |
|---|---|---|
| *Sequential IDs (Base62 Encoded)* | - Simple and easy to implement.<br/>- Efficient for database indexing and querying. | - Sequential IDs can reveal information about the number of records in your database.<br/>- They are predictable, which might be a security concern. |
| *UUIDs (Universally Unique Identifier)* | - UUIDs are unique across all time and space, reducing the chance of collision.<br/>- They don't reveal the sequence of the record creation. | - UUIDs, typically 32 characters long, are truncated to 15 characters in this project, which could potentially increase the risk of collisions.<br/>- They are not as efficient to index and query in a database compared to incremental integers. |

## Sequential IDs (Base62 Encoded) vs UUIDs

### Sequential IDs (Base62 Encoded)

**Pros**
- **Simplicity**: This approach is straightforward to implement. You just need to increment the ID for each new record.
- **Efficiency**: Sequential IDs are efficient for database indexing and querying because databases are optimized for handling ordered data.

**Limitations & Workarounds**
- **Information Disclosure**: Sequential IDs can reveal information about the number of records in your database. This might be a concern if you want to keep this information private.
- **Predictability**: Since the IDs are sequential, they are predictable. This might be a security concern if an attacker can guess the ID of a record and access it without authorization. A possible workaround is to add a random element or a hash to the ID to make it less predictable.

### UUIDs (Universally Unique Identifier)

**Pros**
- **Uniqueness**: UUIDs are unique across all time and space, which reduces the chance of collision. This means that you can generate a UUID knowing that it doesn't clash with any other UUID.
- **Sequence Concealment**: They don't reveal the sequence of the record creation, which can be a privacy advantage.

**Limitations & Workarounds**
- **Length**: UUIDs are typically 32 characters long. In this project, they are truncated to 15 characters, which could potentially increase the risk of collisions. A possible workaround is to use a larger character set for encoding the UUIDs.
- **Efficiency**: UUIDs are not as efficient to index and query in a database compared to incremental integers. This is because databases are optimized for ordered data, and UUIDs are random.

### Proposed Solution

In the end, **Sequential IDs (Base62 Encoded)** were chosen because of their simplicity and efficiency. While they do have some limitations, these can be mitigated with appropriate workarounds. The efficiency of Sequential IDs in database operations is a significant advantage, especially in large-scale applications where performance is a critical factor.



### Back of the envelope estimation for Sequential IDs (Base62 Encoded)
In a Base62 system, we have 62 possible characters (26 lowercase letters, 26 uppercase letters, and 10 digits). If we're using an 8-character string for our IDs, the total number of unique IDs we can generate is calculated as follows:

- **Total unique IDs** = 62^8 = 218,340,105,584,896

If we create 1000 new records per second, the time it would take to exhaust all possible IDs is calculated as follows:

- **Total seconds per year** = 60 seconds/minute * 60 minutes/hour * 24 hours/day * 365 days/year = 31,536,000 seconds/year
- **Years to exhaust all IDs** = Total unique IDs / (New records per second * Total seconds per year) 
  = 218,340,105,584,896 / (1000 * 31,536,000) 
  = approximately 6,912 years

### Strategies for Scaling

- **Caching**: Implement a caching layer to store the most frequently accessed URLs. This can significantly reduce the load on your database and improve response times.
- **Load Balancing**: Use a load balancer to distribute network traffic across multiple servers. This ensures no single server bears too much demand.

### Things to Watch Out For

- **ID Generation**: If you're using sequential IDs, make sure the ID generation is thread-safe and can handle multiple servers. You don't want two servers to generate the same ID.
- **Cache Invalidation**: If you're using a cache, you need to ensure that the cache is always up-to-date. If the data changes in the database, you need to invalidate the cache.
