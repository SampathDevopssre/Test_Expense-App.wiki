“What is an Application Load Balancer?”

```AWS Application Load Balancer is a Layer 7 load balancer designed for HTTP and HTTPS traffic. It distributes incoming requests across healthy targets such as EC2 instances, supports health checks, host-based and path-based routing, TLS termination, and is commonly used to build highly available applications across multiple Availability Zones```

```
<img width="1126" height="747" alt="image" src="https://github.com/user-attachments/assets/e5e2cbd5-de04-4e45-9301-ec2631e15f3a" />
```

NLB Interview Answer

```
“NLB stands for Network Load Balancer. It operates at Layer 4 and distributes TCP, UDP, and TLS traffic across healthy targets such as EC2 instances, IP addresses, or containers. I would choose NLB when the application requires very high-performance network traffic, low latency, static IP addresses, or protocols other than HTTP/HTTPS. Unlike ALB, NLB does not provide Layer-7 features such as path-based or host-based routing.”

If they ask: “When would you use NLB?”

“For a normal HTTP/HTTPS web application, I would generally prefer ALB because it provides Layer-7 routing. I would use NLB for TCP/UDP workloads, static-IP requirements, high connection volumes, or when the application requires Layer-4 load balancing.”

```
Scenario question

Interviewer: “You have a web application running HTTPS. Would you choose ALB or NLB?”

“I would normally choose ALB because the application uses HTTP/HTTPS and may benefit from Layer-7 capabilities such as host-based routing, path-based routing, TLS termination, and HTTP-aware health checks.”

Interviewer: “What if the application requires a static IP and handles raw TCP traffic?”

“Then I would consider NLB because it operates at Layer 4, supports TCP traffic and provides static IP capabilities.”

Strong one-line answer to memorize

“ALB is my choice for intelligent HTTP/HTTPS Layer-7 routing; NLB is my choice for high-performance Layer-4 TCP/UDP/TLS traffic, especially when static IPs are required.”
```
The OSI model organizes these responsibilities into 7 layers.

<img width="1127" height="613" alt="image" src="https://github.com/user-attachments/assets/f09746e3-0a44-4606-9229-8a51b6516d1b" />

Why do we even need layers?

Because each part of networking has a different responsibility.

Imagine everything was one giant networking mechanism. Troubleshooting would be extremely difficult.

Instead, you can investigate layer by layer.

```
For example:

"Expense-App isn't working."

Don't randomly restart everything.

Start troubleshooting:

Can I reach the IP?
        ↓
       L3

Can I connect to port 8080?
        ↓
       L4

Does HTTP /health return 200?
        ↓
       L7
```

Interview answer

If asked “What is the difference between Layer 4 and Layer 7 load balancing?”:

“Layer 4 load balancing operates at the transport layer and routes TCP or UDP traffic based on network connection information such as protocol and port. AWS NLB is a Layer-4 load balancer. Layer 7 load balancing understands application protocols such as HTTP and HTTPS and can make routing decisions using hostnames, paths, headers and other HTTP information. AWS ALB operates at Layer 7.”

For your DevOps interviews, get L3, L4 and L7 very strong first. Those three will connect directly to what we're building with VPC → routes → Security Groups → EC2 → Nginx → ALB/NLB → application troubleshooting.

What should you study for DevOps?

Don't spend days memorizing every OSI definition. Prioritize:

1. IP addresses + CIDR
          ↓
2. Subnets
          ↓
3. Routing
          ↓
4. TCP vs UDP
          ↓
5. Ports
          ↓
6. DNS
          ↓
7. HTTP/HTTPS
          ↓
8. TLS
          ↓
9. Security Groups / firewalls
          ↓
10. ALB vs NLB
          ↓
11. NAT / Internet Gateway
          ↓
12. Troubleshooting with
    curl, nc, dig/nslookup,
    ss, traceroute
# ** AWS WAF ** #
AWS WAF is a Layer-7 web application firewall that helps protect web applications and APIs from malicious HTTP/HTTPS requests. We can associate it with supported AWS resources such as ALB, CloudFront, or API Gateway and configure managed or custom rules to control threats such as common web exploits, malicious IPs, and excessive request rates. WAF complements Security Groups: Security Groups control network-level access, while WAF inspects application-layer web requests
