# Personal-URL-Shortener

A URL shortener is a service that takes a long URL (web address) and converts it into a short, easy-to-share link.

Example
Long URL: https://www.example.com/articles/2025/12/10/how-to-learn-openshift-kubernetes-docker
Shortened URL: https://sho.rt/5k2m

When a user clicks the short link, the service redirects them to the original long URL.

### How It Works (Simplified)
1. User Submits Long URL
E.g., via a form or API request.

2. Generate a Short Code
E.g., 5k2m (random or hashed)

3. Store Mapping in Database
short_code	long_url
5k2m	https://www.example.com/articles/
...

4. Return Short URL
Example: https://sho.rt/5k2m

5. Redirect on Click
When someone visits https://sho.rt/5k2m, the backend looks up the mapping and redirects the browser to the original URL.
