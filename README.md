## I fix VPNs, servers and tunnels that keep breaking

I also build private networks and cloud setups that stay up, and I test failover by killing the main server.

### Client work

A Next.js site kept throwing Cloudflare 520 errors. I logged 27 incidents and traced them to the tunnel, not the server. **Moving it from HTTP/2 to QUIC stopped the errors.** [How I found it](https://habib-here.github.io/work/cloudflare-tunnel/)

### Open source

- **[Zero trust WireGuard control plane](https://github.com/habib-here/Automated-Zero-Trust-WireGuard-VPN-Control-Plane)**: run a WireGuard VPN from a dashboard, not hand-edited config files. Built with Muhammad Akash Waris and Abdullah Noman.
- **[SecureGrant](https://github.com/habib-here/SecureGrant)**: encrypted file sharing where each access pass works once and expires in 75 seconds.
- **[Quorum](https://habib-here.github.io/projects/quorum/)**: a Postgres setup that kept every confirmed write through 6 failure drills.

### Hire me

Got a server, VPN or tunnel that's misbehaving? **[Send me the job on Upwork](https://www.upwork.com/freelancers/~010f699ec80aa88a90)** or email [habib@vulnfox.com](mailto:habib@vulnfox.com).

[Website](https://habib-here.github.io) · [VulnFox](https://vulnfox.com) · [LinkedIn](https://www.linkedin.com/in/habib-here) · [Gmail](mailto:hcryptoismine@gmail.com)
