AgeGuesser is deployed on the AWS cloud and orchestrated by Kubernetes.

The system is currently made of 4 nodes in the eu-central-1, eu-south-1, us-east-1 and eu-north-1 regions.

<p align="center">
<a href="https://ibb.co/yYPvWZF"><img src="https://i.ibb.co/MGSwMtk/aws-high-level-Page-2-4.jpg" alt="aws-high-level-Page-2-4"></a>
</p>

The k8s deployment has been setup from scratch using [k3sup](https://github.com/alexellis/k3sup), a [k3s](https://k3s.io/) wrapper that allows you to bootstrap a cluster just using SSH.

# WebServer and DNS
This is the one and only directly accessible service of the system. [Traefik](https://traefik.io/) has been the final webserver of choice, over the more classic nginx, due to its high configurability in a k8s cluster.
It is configured in order to enable secure HTTPS connections, using Zero-SSL as certificate issuer.
Cloudflare has been adopted as DNS provider, due to its optimizations, low dns-propagation time and free HTTPS certificates.
<p align="center">
<a href="https://ibb.co/w0HJwVg"><img src="https://i.ibb.co/mDsvXkT/agtraefik.png" alt="agtraefik" border="0"></a>
</p>

# Backend
Publicly accessible at [backend.ageguesser.com](https://backend.ageguesser.com/), is deployed using an Horizontal Pod Autoscaler (HPA), with a minimum of 1 replica and a maximum of 4.

# Frontend
Publicly accessible at [ageguesser.com](https://ageguesser.com/), is deployed using an Horizontal Pod Autoscaler (HPA), with a minimum of 1 replica and a maximum of 2.

# Prometheus

# Grafana