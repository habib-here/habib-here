<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/card-dark-phone.svg">
  <source media="(max-width: 600px)" srcset="assets/card-light-phone.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/card-dark.svg">
  <img src="assets/card-light.svg" width="100%" alt="Habib Ahmed, cloud and network security engineer. Portrait drawn in text characters, next to a list of the tools he works with.">
</picture>

I build private networks, Linux servers and cloud setups that stay up and stay closed to strangers. WireGuard access with no public SSH, servers that only answer to Cloudflare, and failover tested by killing the main server.

I work from Pakistan (UTC+5) and co-founded [VulnFox](https://vulnfox.com), a three-person engineering team.

**[Hire me on Upwork](https://www.upwork.com/freelancers/~010f699ec80aa88a90)** · [Website](https://habib-here.github.io) · [LinkedIn](https://www.linkedin.com/in/habib-here) · [habib@vulnfox.com](mailto:habib@vulnfox.com) · [hcryptoismine@gmail.com](mailto:hcryptoismine@gmail.com)

## From client work

A Next.js site kept throwing Cloudflare 520 errors, and the server looked like the obvious suspect. I logged 27 incidents. The apps answered every time, but the tunnel kept dropping. **Moving it from HTTP/2 to QUIC stopped the errors.** [How I found it](https://habib-here.github.io/work/cloudflare-tunnel/)

## Code you can read

**[Zero trust WireGuard control plane](https://github.com/habib-here/Automated-Zero-Trust-WireGuard-VPN-Control-Plane)**<br>
Runs a WireGuard VPN from an API and a dashboard instead of hand-edited config files. Every admin needs a one-time code to sign in, and every change goes into a signed log you can check offline. Python, FastAPI, PostgreSQL, Redis. Built with Muhammad Akash Waris and Abdullah Noman.

**[SecureGrant](https://github.com/habib-here/SecureGrant)**<br>
Encrypted file storage where access is a signed pass that works once and expires in 75 seconds. Files are decrypted in the browser. Rust and WebAssembly, with a threat model that says what it doesn't protect.

## Systems I broke on purpose

- [Quorum](https://habib-here.github.io/projects/quorum/): killed the leader of a Postgres cluster. **No confirmed write lost in 6 failure drills.**
- [Exit Ramp](https://habib-here.github.io/projects/exit-ramp/): killed the main site of a two-site app. **Reads back in 5.1 seconds, writes in 15.6.**
- [Meshgate](https://habib-here.github.io/projects/meshgate/): tested who can reach what across an office and two clouds. **30 of 30 checks right.**
- [Sentinel Sweep](https://habib-here.github.io/projects/sentinel-sweep/): scanned deliberately weak cloud code. **5 fixes closed every attack path found.**

All four run in Docker. Each page has a short video, the numbers and what I didn't test.

## Writing

- [Your HA Postgres should be able to count its lost writes](https://habib-here.github.io/writing/counting-lost-writes/)
- [Closing SSH to the world broke zero attack paths](https://habib-here.github.io/writing/closing-ssh-broke-zero-paths/)

## Work with me

Got a server, VPN or tunnel that's misbehaving? [Tell me what it's doing](mailto:habib@vulnfox.com) or [send me the job on Upwork](https://www.upwork.com/freelancers/~010f699ec80aa88a90).

I work with WireGuard, pfSense, OpenWrt, nftables, Cloudflare, NGINX, Docker, Ubuntu, Debian, Hetzner, Oracle Cloud, Prometheus, Grafana, PostgreSQL, GitHub Actions and Python.
