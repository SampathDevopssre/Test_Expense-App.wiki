Nginx is the web server and reverse proxy serving the built React files and forwarding API requests to Node.js.
```
In our application, Nginx acts as the frontend web server and reverse proxy. It serves the React static content and forwards /api requests to the Node.js backend over its private network endpoint. I work with Nginx configuration, proxy headers, TLS, access/error logs, timeouts and upstream troubleshooting. In production, I also understand how Nginx fits behind an AWS load balancer or as an ingress layer in Kubernetes."
```

several web servers/proxies are common

<img width="1148" height="588" alt="image" src="https://github.com/user-attachments/assets/2999de85-9623-44f4-bb99-00a468bf9539" />

# ## **What is Nginx, and why do you use it?**

Nginx is a high-performance web server and reverse proxy server. It is commonly used to handle incoming HTTP/HTTPS requests and forward them to backend application servers.

In short: Nginx is often the front door of a web application. It handles things like HTTPS, routing, static files, caching, and load balancing, while your application focuses on the actual business logic.

# **Web server vs reverse proxy — what's the difference?**

A web server directly handles HTTP requests and usually serves static content 
reverse proxy sits in front of one or more backend servers and forwards client requests to them

"A web server serves content directly to the client, whereas a reverse proxy receives the client's request and forwards it to a backend server. Nginx can act as both a web server and a reverse proxy."

# **How does proxy_pass work?**
proxy_pass is an Nginx directive used to forward a client request to a backend server.

proxy_pass is an Nginx directive used in a location block to forward client requests to a backend server. For example, if Nginx receives /api/users, it can forward that request to a Node.js application running on port 3000. This allows Nginx to work as a reverse proxy and provides benefits like security, routing, load balancing, and SSL termination. I also need to be careful about the trailing slash in proxy_pass because it affects how the request URI is rewritten



