# URL Shortening Approach

| Identifier Type | Pros | Limitations and Workarounds |
|---|---|---|
| *Sequential IDs (Base62 Encoded)* | - Simple and easy to implement.<br/>- Efficient for database indexing and querying. | *Limitations:<br/>- Sequential IDs can reveal information about the number of records in your database.<br/>- They are predictable, which might be a security concern.<br/>Workaround:*<br/>- Continue using Base62 encoding to obfuscate the IDs. |
| *UUIDs (Universally Unique Identifier)* | - UUIDs are unique across all time and space, reducing the chance of collision.<br/>- They don't reveal the sequence of the record creation. | *Limitations:<br/>- They are longer (32 characters) and can make URLs look complex.<br/>- They are not as efficient to index and query in a database compared to incremental integers.<br/>Workaround:*<br/>- You can truncate the UUID to fit within 15 characters, but this increases the risk of collisions. |

## Proposed Solution

![image](https://github.com/user-attachments/assets/ce501532-f66b-4722-af87-3c8a6af24f9e)

The URL shortening application developed uses a base62 encoding of the ID of the URL stored in the database. This approach is simple yet effective. 

When a long URL is submitted to be shortened, the application stores the URL in the database and assigns it a unique ID (typically an auto-incrementing integer). This ID is then base62 encoded to create a unique short URL. Base62 encoding (using characters a-z, A-Z, 0-9) allows for a significant number of unique URLs to be generated.

When a short URL is accessed, the application decodes the base62 string back to the original ID, looks up the URL associated with that ID in the database, and redirects the user to the long URL.

## Limitations

While this approach is efficient and straightforward, it does have a few limitations:

1. *Scalability*: As the number of URLs increases, the length of the short URL will also increase. Although base62 encoding allows for a large number of unique URLs, it may not be sufficient for extremely large-scale applications.

2. *Privacy*: The base62 encoding of an auto-incrementing ID can be easily decoded. This means that anyone can iterate through all the short URLs to find all the long URLs stored in the database.

3. *Collision*: There is possibility this might happen when this service is scaled out two long URLs could be assigned the same ID due to a race condition, resulting in a collision.

## Workarounds

