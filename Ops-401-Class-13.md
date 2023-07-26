## **What is a Reverse Proxy?** ##


1. **What are the benefits of a forward proxy?**

A reverse proxy helps handle web traffic for highly visited websites by spreading requests across multiple servers - this is called load balancing. It acts as a shield, hiding the site's original server IP to protect against targeted attacks like DDoS. It also implements global server load balancing by directing users to the nearest server geographically, reducing load times. It can store temporary data, or cache, to provide quicker access to information. Lastly, a reverse proxy can take care of encrypting and decrypting SSL communications, lightening the load on the origin server.

2. **Explain the differences between a forward and a reverse proxy?**

In simple terms, a forward proxy sits between a user and the web, making sure no website directly interacts with the user's computer. Conversely, a reverse proxy is positioned before a website's server, preventing any user from directly communicating with that server. In essence, a forward proxy guards the user, while a reverse proxy shields the server.

3. **Explain to your manager why your organization might benefit from implementing a reverse proxy?**

Implementing a reverse proxy can bring significant benefits to our organization. It can manage our website traffic more efficiently, improve load times for users worldwide, enhance security by concealing our servers from potential threats, and offload tasks like data caching and SSL encryption from our servers. This leads to a more robust, faster, and safer online presence.

## References ##
https://www.cloudflare.com/learning/cdn/glossary/reverse-proxy/