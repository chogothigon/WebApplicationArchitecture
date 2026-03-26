# Designing a Secure Architecture for Hosting a Public-Facing Web Application

A practical guide to designing secure architectures for self-hosted public-facing applications using defense-in-depth principles.

## Overview

This project explores how to securely host a public-facing web application, with a focus on **self-hosted environments such as home networks or small-scale deployments**.

Rather than focusing on specific tools, this guide takes a **defensive, architecture-first approach**. The goal is to understand how secure systems are designed, and why each layer of defense exists.

This write-up is structured as a teaching guide. Each section builds on the previous one, moving from insecure design toward a more realistic and defensible architecture.

By the end of this guide, you should be able to:

- Identify risks introduced by exposing systems to the internet  
- Understand common attacker workflows and behaviors  
- Apply **defense-in-depth principles** to system design  
- Design a segmented, monitored, and controlled architecture  
- Evaluate when self-hosting is appropriate vs when it is not  

This is not about building a “perfectly secure” system. Instead, the focus is on building systems that are:

- Harder to attack  
- Easier to monitor  
- More resilient when something goes wrong 

## Defining Use Cases and Data Sensitivity

Before building anything, you need to stop and ask a critical question:

> **Do I actually need to expose this to the internet?**

This is one of the most important security decisions you will make. The moment you expose a service publicly, you are placing it in front of the entire internet.

That means:

- Automated scanners will discover it quickly  
- Bots will attempt authentication attacks  
- Known vulnerabilities will be probed continuously  
- Misconfigurations will be identified and exploited  

Because of this, the most effective security decision is often not architectural at all. It is choosing **not to expose the system in the first place**.

### Personal Use

If the system is intended only for you or a small number of trusted users, it should **not be publicly exposed**.

A better approach is to keep services private and access them through a secure tunnel such as a VPN.

Instead:

- Keep services inside your private network  
- Use a VPN such as WireGuard, Tailscale, or OpenVPN for remote access  
- Avoid opening ports on your router  

This approach fundamentally changes your threat model. Instead of defending against the entire internet, you are restricting access to authenticated users over an encrypted channel.

#### Why this matters

- Services are not visible to internet-wide scanning  
- Automated attacks never reach your system  
- Access is intentional and authenticated  
- Entire classes of vulnerabilities are eliminated from exposure  

If a system does not need to be public, **it should not be public**.
### Small Group Access

If access needs to be shared with a small number of trusted users, the default approach should still be **private access with strong authentication**, not public exposure.

At this stage, the focus shifts from networking to **identity and access control**.

Recommended approaches:

- Shared VPN access for authorized users  
- Strong authentication mechanisms  
- Explicit control over who is allowed to connect  

The key idea is that the system is still **not treated as public infrastructure**.

![](./img/1.png)
### Large Scale Public-Facing Applications

If your application must be accessible to a large number of users, the situation changes completely.

At this point, you are operating a **public service**, not just hosting an application.

This introduces additional requirements:

- Availability (uptime and scaling)  
- Abuse prevention (bots, scraping, denial of service)  
- Continuous security exposure  
- Ongoing maintenance and monitoring  

In most cases, it is not practical to self-host these systems from a home network.

Instead, consider:

- VPS providers  
- Managed hosting platforms  
- Cloud providers such as AWS or Azure  

These platforms provide:

- Built-in network protections  
- Scalable infrastructure  
- Managed services  
- Integrated security tooling  

There is a reason most production applications are not hosted on residential networks.

### Mid-Range (Our Focus)

There is a middle ground where self-hosting can make sense.

Examples include:

- Homelabs  
- Personal projects  
- Learning environments  
- Low-scale applications  

In these cases, some level of risk may be acceptable in exchange for:

- Greater control  
- Hands-on learning  
- Use of existing hardware  

However, this comes with an important responsibility:

> **If you expose it, you are responsible for defending it.**

At this level, security is no longer optional. Even small, low-traffic systems are continuously scanned and targeted.

### Key Takeaway

The decision to expose a system should always be intentional.

- If it does not need to be public, keep it private  
- If it must be public, treat it as a target from day one  

Understanding your use case and data sensitivity defines your entire security approach.

## Simple Insecure Setup

To understand how to design a secure system, it helps to first look at a design that fails.

One of the most common ways people host a web application from a home network looks like this:

![](./img/2.png)

If you have ever followed a basic self-hosting tutorial, your setup likely looks very similar to this.

### What’s Actually Happening

In this configuration:

- The router forwards incoming traffic (typically on ports 80 and 443)  
- That traffic is sent directly to a machine inside your network  
- That machine is running both the web application and related services 

From a functionality standpoint, this works:

- It is simple  
- It is fast to set up  
- It requires minimal infrastructure  

For many people, this is where they stop.

### Why This Setup Is Common

This approach is popular for a few reasons:

- Many tutorials teach this exact method  
- It requires very little networking knowledge  
- It produces immediate results  
- It minimizes cost and complexity  

If the goal is simply to get a working application online, this is the fastest path.

### The Problem

This setup solves accessibility, but completely ignores security.

The moment you enable port forwarding, you are:

1. Making your system discoverable to the entire internet  
2. Trusting a single machine to handle all security responsibilities  

There is no filtering, no segmentation, and no meaningful barrier between an external attacker and your internal system.

### What an Attacker Sees

From the outside, your system is indistinguishable from any other public server.

An attacker does not know:

- That it is a personal project  
- That it is low traffic  
- That it is running on a home network  

They only see:

- An open port  
- A responding service  
- A potential target  

From that point forward, the process is typically automated.

### Realistic Attack Flow

Once exposed, systems are quickly targeted by automated tools and botnets.

A typical attack flow looks like this:

1. Scan for open ports  
2. Identify the exposed service  
3. Check for known vulnerabilities  
4. Attempt common attacks (brute-force, injection, misconfigurations)  
5. Gain initial access  
6. Escalate privileges  
7. Access sensitive data or pivot to other systems  

This process runs continuously across the internet.

### Where This Setup Fails

The issue is not just exposure, but how everything is combined into a single system.

#### 1. No Segmentation

- The web server and other services are on the same machine  
- A compromise of the web application immediately exposes any sensitive data or shuts down critical services.  

#### 2. No Isolation

- Services share the same environment  
- There are no boundaries between components  

#### 3. Single Point of Failure

- One vulnerability can lead to full system compromise  

#### 4. No Visibility

- Logging is minimal or nonexistent  
- There is no monitoring or alerting  
- Attacks may go completely unnoticed  

Additionally, once a system is compromised, it can be used as a foothold to attack other devices on the internal network.

### Key Takeaway

An important thing to note is that this setup is not inherently wrong. It is simply incomplete. It solves the problem of "How to I make my website accessible?" but fails to protect it in any way.

## Threat Modeling and Risk Identification

The good news it that now that we have a working, but insecure system, the next step is to understand **what could go wrong**. 

This is where threat modeling becomes important. Every system is different and everyone has different priorities so it is up to you to determine which of these points carry the greatest risk.

Instead of generally labeling a system as insecure, we break it down and analyze it from an attacker’s perspective. The goal is to identify:

- What can be attacked  
- How it can be attacked  
- What the impact would be if it is compromised  

A simple and effective way to structure this is by grouping risks into three categories:

- Technology  
- People  
- Process  

This ensures we are not only focusing on software vulnerabilities, but also on human behavior and operational practices.

### Technology Risks

These are vulnerabilities in the system architecture, software, and configurations.

In the insecure setup, the largest risks come from exposure and lack of separation.

Common examples include:

- Web application vulnerabilities (such as injection attacks or cross-site scripting)  
- Missing or misconfigured TLS  
- Open ports and unnecessary exposed services  
- No separation between web application and other services  

Because all components exist on the same machine, a successful exploit against any one of these points can give access to everything else as well.

### People Risks

Even if the technology is well-designed, human factors can introduce significant risk.

In smaller or self-hosted environments, these risks are often overlooked but you are still human and need to take this into consideration.

Examples include:

- Weak or reused passwords  
- Poor SSH key management  
- Running services with excessive privileges  
- Sharing credentials between users  

Because the current simple system is publicly exposed, attackers will actively attempt:

- Credential stuffing  
- Brute-force login attempts  
- Use of default or leaked credentials  

### Process Risks

Process risks are often the least visible, but they have long-term impact.

Even if a system is secure initially, poor operational practices will degrade its security over time.

Examples include:

- No patching or update strategy  
- No centralized logging or monitoring  
- No backups  
- No incident response plan  

These gaps lead to situations where:

- Known vulnerabilities remain unpatched  
- Attacks are not detected  
- Data loss becomes permanent  

### Attacker Perspective (Putting It Together)

When these risks are combined, the attack path becomes straightforward.

A typical sequence looks like this:

1. Scan for open ports  
2. Identify the exposed service  
3. Probe for vulnerabilities  
4. Exploit the weakest point  
5. Gain initial access  
6. Escalate privileges  
7. Move laterally if possible  
8. Access or exfiltrate sensitive data  

In the insecure setup we just discussed, one major issue stands out:

> **Lateral movement requires almost no effort because there is no separation between components.**

Once an attacker gains access to the web server, your entire network is compromised.

![](./img/3.png)

## Secure Architecture Design

Now that we understand how the simple setup fails, the next step is to redesign the system with security in mind.

The goal is not to eliminate all risk, but to build a system where:

- Exposure is minimized  
- Access is controlled  
- Movement is restricted  
- Activity is visible  

This is achieved through **defense-in-depth**, where multiple layers work together to reduce the likelihood and impact of compromise.

Each of the following principles addresses a specific weakness identified in the previous section.

### 1. Network Segmentation (DMZ)

Segmentation is one of the most effective ways to limit the impact of a compromise.

Instead of placing everything on a single machine, we separate components into different network zones:

![](./img/4.png)
#### Why it works

- The web server is isolated from the internal network 
- The other devices are not directly exposed to the internet  
- An attacker must cross additional boundaries to reach sensitive data  

This reduces the blast radius of an attack and makes lateral movement from the server to other  systems on the network significantly more difficult.

### 2. Reverse Proxy

A reverse proxy is a server that sits in front of web servers, acting as an intermediary. It can be used to manage incoming traffic, can improve performance through caching, and can even do load balancing if you have multiple servers:

![](./img/5.png)

#### Why it works

- Backend systems are not directly exposed
- TLS Termination can be handled in the Proxy
- Traffic can be filtered, logged, and rate-limited  

This allows you to centralize security controls instead of configuring them individually on each service and gives you far more control over exactly which types of internet traffic are reaching your web server.

#### Common tools

- Nginx  
- HAProxy  
- Caddy  

### 3. Firewall and Least Privilege

A firewall is only effective if it enforces strict rules.

The default approach should be:

> **Deny everything unless explicitly allowed**

Examples:

- Allow inbound HTTPS (port 443)  
- Block direct access to internal services  
- Restrict communication when possible  

This applies not just to networks, but also to services and users.

### 4. Service Isolation

Each major component should run in its own environment.

This can be done using:

- Separate virtual machines  
- Containers  
- Dedicated hosts  

Example separation:

![](./img/6.png)

#### Why it works

- A compromise in one service does not automatically affect others  
- Security boundaries exist between components  
- Permissions can be tightly scoped per service  

This directly addresses the single point of failure in the insecure setup.

### 5. Encryption Everywhere

All sensitive communication should be encrypted.

This includes:

- External traffic (HTTPS)  
- Internal traffic between services  

Examples:

- Web traffic secured with TLS certificates  
- Database connections secured with TLS  
- API communication encrypted internally  

#### Why it works

Even if an attacker gains access to the network, encrypted traffic prevents easy interception and data leakage.

### 6. Monitoring and Logging

Visibility is a critical part of defense.

At a minimum, you should:

- Enable web server access and error logs  
- Log authentication attempts  
- Monitor unusual traffic patterns  

More advanced setups may include:

- Centralized log aggregation  
- Dashboards for visibility  
- Alerts for suspicious behavior  

#### Why it works

- Attacks can be detected early  
- Incidents can be investigated  
- Systems can be improved based on real data  

Without logging, compromises may go completely unnoticed.

### Bringing It All Together

A more secure architecture now might look like this:

![](./img/7.png)

Key characteristics:

- Only one controlled entry point  
- Segmented network zones  
- Restricted communication paths  
- Encrypted traffic  
- Observable system activity  

Compared to the simple setup:

- The attacker only sees the reverse proxy  
- Internal systems are hidden and protected  
- Lateral movement is limited  
- Activity can be monitored and analyzed  

### Key Takeaway

Security is achieved through layers, not individual tools.

Each design decision should answer one of the following:

- Does this reduce exposure?  
- Does this limit access?  
- Does this restrict movement?  
- Does this improve visibility?  

If it does not contribute to one of these goals, it likely does not improve security.
## Tradeoffs and Real Application Considerations

Designing a secure architecture is not just about applying best practices. Every layer of security introduces tradeoffs.

These tradeoffs typically fall into four categories:

- Complexity  
- Performance  
- Cost  
- Operational overhead  

Understanding these constraints is critical when deciding how far to go with your design.

### Complexity

Each additional security control introduces more components and configuration.

For example:

- Network segmentation requires VLANs or multiple subnets  
- Reverse proxies require routing and TLS configuration  
- Firewalls require carefully defined rules  
- Monitoring requires log collection and analysis  

As complexity increases:

- Misconfigurations become more likely  
- Troubleshooting becomes more difficult  
- The system becomes harder to maintain over time  

It is possible to build a highly secure system that is also fragile if it is not well understood.

### Performance

Security controls can introduce additional latency.

Examples:

- TLS encryption adds processing overhead  
- Reverse proxies introduce an extra hop  
- Firewalls inspect and filter traffic  

For small-scale applications, this impact is usually minimal. However, for larger systems or high-performance applications, it must be considered.

The goal is not to eliminate overhead, but to ensure it is acceptable for the use case.

### Cost

Even in a home environment, security can introduce costs:

- Additional hardware for segmentation or isolation  
- Separate systems for web, application, and database layers  
- Storage for logs and backups  

In cloud environments:

- Managed services reduce operational effort  
- Costs become recurring rather than one-time  

There is always a balance between:

- Paying with money (cloud services)  
- Paying with time and effort (self-hosting)  

### ISP Limitations

Home networks are not designed for hosting public services.

Common limitations include:

- Dynamic IP addresses requiring dynamic DNS  
- Carrier-grade NAT (CGNAT) preventing inbound connections  
- Blocked ports such as 80 or 443 on residential plans  
- Bandwidth and reliability constraints  

These limitations can make self-hosting more difficult or unreliable.

### Operational Overhead

Security is not a one-time setup. It requires continuous effort.

Ongoing responsibilities include:

- Applying system and software updates  
- Monitoring logs and investigating anomalies  
- Reviewing firewall and access rules  
- Performing regular backups and testing recovery  

Without consistent maintenance, even a well-designed system will become insecure over time.

### Key Takeaway

Security is always a balance.

- More security increases complexity  
- More simplicity increases risk  

The goal is to find a level of security that you can **understand, maintain, and operate effectively**.

A smaller, well-managed system is often more secure than a complex system that is poorly maintained.
## Conclusion

Designing a secure system is not about adding as many tools as possible. It is about making **intentional decisions** that reduce risk and improve your ability to respond when something goes wrong.

Throughout this guide, we moved from a simple but vulnerable setup to a more structured and defensible architecture. The goal was not perfection, but improvement through layered design.

### Core Principles

The following principles should guide any system that is exposed to the internet:

- **Minimize exposure**  
  Only expose what is absolutely necessary. If a service does not need to be public, keep it private.

- **Segment your network**  
  Separate systems into different zones to limit how far an attacker can move.

- **Isolate services**  
  Do not run everything on a single machine. Separation reduces the impact of compromise.

- **Encrypt all communication**  
  Protect data in transit, both externally and internally.

- **Apply least privilege**  
  Only allow the minimum access required for systems and users to function.

- **Maintain visibility**  
  Logging and monitoring are critical for detecting and responding to threats.

### What This Means in Practice

A secure system is not one that cannot be attacked. It is one that:

- Is harder to exploit  
- Limits the damage when compromised  
- Provides visibility into what is happening  
- Can recover from failure  

This is the essence of **defense-in-depth**.

Each layer adds resistance:

- Firewalls reduce exposure  
- Reverse proxies control entry points  
- Segmentation limits movement  
- Isolation contains failures  
- Monitoring enables detection  

No single layer is sufficient on its own, but together they create a resilient system.

### Final Takeaway

If you expose a system to the internet, you should assume:

- It will be discovered  
- It will be scanned  
- It will be attacked  

Security is not optional in that environment.

> Every exposed service is a responsibility.

Make deliberate decisions about what you expose, how you expose it, and how you defend it.

### References

- OWASP Top Ten - https://owasp.org/www-project-top-ten/  
- DMZ - https://www.fortinet.com/resources/cyberglossary/what-is-dmz
- Reverse Proxy - https://www.cloudflare.com/learning/cdn/glossary/reverse-proxy/
- Firewalls - https://www.paloaltonetworks.com/cyberpedia/firewall-best-practices
- ChatGPT (used for structuring explanations, initial research, and grammar)


