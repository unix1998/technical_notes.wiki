In OpenShift, the default container runtime interface (CRI) is CRI-O. CRI-O is a lightweight container runtime specifically designed for Kubernetes, providing a reliable and efficient way to run containerized applications.

"runc" and "crun" are both low-level container runtimes that can be used by CRI-O:

1. **runc**: This is the default low-level container runtime used by CRI-O. It is a lightweight and portable runtime for running containers, which adheres to the Open Container Initiative (OCI) standards. runc provides the fundamental container runtime functionalities, such as creating, starting, and managing the container lifecycle.

2. **crun**: This is an alternative low-level container runtime that is designed to be fast and lightweight. It is written in C and aims to offer better performance and lower resource consumption compared to runc. crun is also compatible with OCI standards and can be used as a drop-in replacement for runc in CRI-O.

In essence, while CRI-O acts as the interface between Kubernetes and the container runtime, runc and crun are the actual executables that handle the low-level operations of running containers. Users can choose to use crun instead of runc with CRI-O for potential performance improvements.