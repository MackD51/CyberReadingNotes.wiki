## **Compute Abstractions on AWS** ##


1. **Explain the levels of abstraction in AWS to someone without a technical background.**

Using AWS, the levels of abstraction can be explained as follows: Instance: Think of it as a virtual computer you can rent to run your applications.
Container: It's like a portable environment that holds all the necessary components for your software to run. Function: Break your applications into small, independent functions that execute on demand without managing servers. Bare Metal: Direct access to the physical servers in the cloud for specialized needs. These abstractions in AWS provide flexibility and simplicity, allowing you to focus on your applications without worrying about the underlying infrastructure.

2. **What are the control plane and data plane responsible for in container abstraction?**

Control Plane: Manages and orchestrates containers, handling tasks like lifecycle management, scheduling, and coordination. Data Plane: Handles data traffic and communication between containers, routing requests, load balancing, and enforcing network policies. The control plane manages containers, while the data plane manages data traffic between them.

3. **Where does AWS Lambda fall in the layers of abstraction and what makes it so special?**

AWS Lambda falls under the function abstraction layer in AWS. It is special because it allows you to run code without managing servers. It automatically scales based on demand, offers cost efficiency, and integrates well with other AWS services in event-driven architectures.


## **References** ##
https://aws.amazon.com/blogs/architecture/compute-abstractions-on-aws-a-visual-story/