# URL Shortening Approach

![image](https://github.com/user-attachments/assets/ce501532-f66b-4722-af87-3c8a6af24f9e)

## Proposed Solution

The URL shortening application developed uses a base62 encoding of the ID of the URL stored in the database. This approach is simple yet effective. 

When a long URL is submitted to be shortened, the application stores the URL in the database and assigns it a unique ID (typically an auto-incrementing integer). This ID is then base62 encoded to create a unique short URL. Base62 encoding (using characters a-z, A-Z, 0-9) allows for a significant number of unique URLs to be generated.

When a short URL is accessed, the application decodes the base62 string back to the original ID, looks up the URL associated with that ID in the database, and redirects the user to the long URL.

## Limitations

While this approach is efficient and straightforward, it does have a few limitations:

1. *Scalability*: As the number of URLs increases, the length of the short URL will also increase. Although base62 encoding allows for a large number of unique URLs, it may not be sufficient for extremely large-scale applications.

2. *Privacy*: The base62 encoding of an auto-incrementing ID can be easily decoded. This means that anyone can iterate through all the short URLs to find all the long URLs stored in the database.

3. *Collision*: There is possibility this might happen when this service is scaled out two long URLs could be assigned the same ID due to a race condition, resulting in a collision.

## Workarounds

