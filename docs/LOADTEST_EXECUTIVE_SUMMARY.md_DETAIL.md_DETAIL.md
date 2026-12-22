Load Testing & Capacity Benchmark Summary (100-User Scale)

Environment Baseline: VirtualBox VM (Ubuntu 26.04 LTS), 2 vCPU / 4 GB RAM (+ 2 GB Swap) / 80 GB LVM Disk, hosting Mattermost + PostgreSQL and Nextcloud + MariaDB + Redis via Docker Compose.

1. Mattermost Concurrent Load Testing (k6 + htop / iostat)


Workload Scenario	Concurrent VUs	Total Reqs	Failure Rate	Median Latency	P95 Latency	Throughput	Server Resource & Bottleneck Analysis
1. Baseline Connectivity Probe
	10	708	0.00%	-	-	23.60/s	Light load (Load Avg: 0.70)
2. Single-Account Re-Login Stress
	50	952	36.13%	-	-	-	Triggered built-in brute-force lockout (HTTP 401)
3. 50-Bot Morning Login Surge
	50	600	0.00%	369.53 ms	10.69 s	16.12/s	CPU hit 100% saturation (bcrypt hashing); RAM 1.12 GB
4. 50-User Daily Chat + PNG Upload (Single Login + 70% Text / 30% Media)
	50	1,187	0.00%	35.04 ms	1.05 s	38.22/s	Smooth steady state; 788 text/media posts in 30s
5. 100-User Peak Media Storm
	100	1,007	12.81%	182.35 ms	22.04 s	32.30/s	CPU 97%–100% (hardware breaking point); RAM 1.25 GB


Key Engineering Takeaways

• Incident Troubleshooting: Diagnosed the initial 36.13% failure via docker logs (checkUserLoginAttempts HTTP 401), resolved it by batch-provisioning 100 isolated accounts (bot1–bot100) via mmctl, raised TeamSettings.MaxUsersPerTeam to 200, and refactored scripts to reuse session tokens.
• Production Sign-Off: Assuming a standard 10%–20% active concurrency ratio for a 100-person company, the 50-VU mixed workload (0.00% failure, 35.04 ms median latency) delivers a 2.5x safety margin with zero Swap usage, meeting production readiness criteria.
• Scaling Roadmap: 2 vCPU is the primary bottleneck during extreme 100-user simultaneous spikes (12.81% timeout). Enabling Nginx Proxy Manager caching and scaling vertically to 4 vCPU is recommended when expanding to 200 users.

2. Nextcloud WebDAV Disk I/O Benchmark (Pending Next Phase ⏳)


Workload Scenario	Concurrent VUs	File Size	Failure Rate	Avg Latency	Disk Throughput	Disk Utilization (%util)
1. Concurrent WebDAV Upload (PUT)
	TBD	TBD	TBD	TBD	TBD	TBD
2. Concurrent WebDAV Download (GET)
	TBD	TBD	TBD	TBD	TBD	TBD
