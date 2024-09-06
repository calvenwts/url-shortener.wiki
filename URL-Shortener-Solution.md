# URL Shortening Approach

| Identifier Type | Pros | Limitations & Workarounds |
|---|---|---|
| *Sequential IDs (Base62 Encoded)* | - Simple and easy to implement.<br/>- Efficient for database indexing and querying. | - Sequential IDs can reveal information about the number of records in your database.<br/>- They are predictable, which might be a security concern. |
| *UUIDs (Universally Unique Identifier)* | - UUIDs are unique across all time and space, reducing the chance of collision.<br/>- They don't reveal the sequence of the record creation. | - UUIDs, typically 32 characters long, are truncated to 7 characters in this project, which could potentially increase the risk of collisions.<br/>- They are not as efficient to index and query in a database compared to incremental integers. |

## Sequential IDs (Base62 Encoded) vs UUIDs

### Sequential IDs (Base62 Encoded)

**Pros**
- This approach is straightforward to implement. You just need to increment the ID for each new record.
- Sequential IDs are efficient for database indexing and querying because databases are optimized for handling ordered data.

**Limitations & Workarounds**
- Sequential IDs can reveal information about the number of records in your database. This might be a concern if you want to keep this information private.
- Since the IDs are sequential, they are predictable. This might be a security concern if an attacker can guess the ID of a records. A possible workaround is to add a random element such as an IV/salt or a hash to the ID to make it less predictable similar to [Twitter Snowflake](https://en.wikipedia.org/wiki/Snowflake_ID), however with the length of the generated ID its simpler to implement UUID approach.

### UUIDs (Universally Unique Identifier)

**Pros**
- UUIDs are unique across all time and space, which reduces the chance of collision. This means that you can generate a UUID knowing that it doesn't clash with any other UUID.
- They don't reveal the sequence of the record creation, which can be a privacy advantage.

![image](https://github.com/user-attachments/assets/ee0307f9-7708-4233-bbf3-a6ec5831adb3)
(Figure 1)

**Limitations & Workarounds**
- UUIDs are typically 32 characters long. In this project, they are truncated to 7 characters, which could potentially increase the risk of collisions. A possible workaround is to check before use (refer Figure 1)- UUIDs are not as efficient to index and query in a database compared to incremental integers. This is because databases are optimized for ordered data, and UUIDs are random.

## Proposed Solution
![image](https://github.com/user-attachments/assets/a14a19de-fba0-4bbc-b5bc-8c098d855e02)
(Figure 2)

In conclusion, **Sequential IDs (Base62 Encoded)** was chosen because of its guarantee for no duplicated and collisions and efficiency for query assuming there is no caching implemented yet (Refer Figure 2). Despite having some limitations, these can be mitigated with appropriate workarounds. This solution was specifically selected with the intention to smoothly transition to the final implementation discussed in `Scaling the Url Shortener` section using a ticket/counter system.

## Scaling the Url Shortener

![image](https://github.com/user-attachments/assets/8ae30876-d1b8-4f44-8a51-87b683066eab)

- **Caching**: Implement a caching layer to store the most frequently accessed URLs. This can significantly reduce the load on your database and improve response times.
- **Load Balancing**: Use a load balancer to distribute network traffic across multiple servers. This ensures no single server bears too much demand.
- **ID Generation**: When using sequential IDs in a distributed environment with multiple servers, it's important to ensure the ID generation system scales properly. One common approach is to use a [Ticket Server](https://code.flickr.net/2010/02/08/ticket-servers-distributed-unique-primary-keys-on-the-cheap/), which generates a unique primary keys for each server. The trade off for this would be that the ticketing service would be a is a **Single point of failure**, potentially a bottleneck if requests to this service spikes. 

- To achieve high availability, the ticketing service could be distributed across multiple instances behind a load balancer using a round-robin strategy. Each instance could maintain its own incremental counter (e.g., one using even numbers and another using odd numbers). While this might cause the counters to drift over time, the impact is minimal for now. However, this approach introduces significant operational overhead and architectural complexity, which may outweigh its benefits at this stage.
- **Honest Caveat:** While Apache Zookeeper is often recommended for coordinating distributed systems and managing unique ID generation in such environments, it's beyond my current expertise therefore I didn't pursue this area. 

---

### Back of the envelope estimation for Sequential IDs (Base62 Encoded)
In a Base62 system, we have 62 possible characters (26 lowercase letters, 26 uppercase letters, and 10 digits). If we're using an 7-character string for our IDs, the total number of unique IDs we can generate is calculated as follows:

- **Total unique IDs** = 62^7 = 3,521,614,606,208

If we create 1000 new records per second, the time it would take to exhaust all possible IDs is calculated as follows:

- **Total seconds per year** = 60 seconds/minute * 60 minutes/hour * 24 hours/day * 365 days/year = 31,536,000 seconds/year
- **Years to exhaust all IDs** = Total unique IDs / (New records per second * Total seconds per year) 
  = 3,521,614,606,208 / (1000 * 31,536,000) 
  = approximately 111.5 years


| Field         | Size (bytes) | Description                                                                 |
| ------------- | ------------ | --------------------------------------------------------------------------- |
| url         | 100          | Let's assume an average length of 100 characters. |
| title       | 50           | Let's assume an average length of 50 characters.                             |
| description | 200          | Let's assume an average of 200 characters.        |
| image       | 100          | Let's assume an average length of 100 characters. |
| views_count | 4            | An integer in most systems is 4 bytes.                                       |
| created_at  | 8            | A datetime in most systems is 8 bytes.                                       |
| updated_at  | 8            | A datetime in most systems is 8 bytes.                                       |


- Adding these up, we get a total of 470 bytes per record.
- Now, let's say you're planning to store 1 billion (1,000,000,000) records. The total storage needed would be:
- Total Storage = 470 bytes/record * 1,000,000,000 records = 470,000,000,000 bytes = 470 GB
- This is a rough estimation for links table data.
