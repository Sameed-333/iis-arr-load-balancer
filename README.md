# IIS ARR Load Balancer (Server Farm)

This mini-project demonstrates configuring an IIS-based load balancer using **Application Request Routing (ARR)**. It covers installing ARR, creating a **Server Farm**, and configuring caching, health monitoring, and load balancing with basic monitoring/management.

**Course:** System & Network Administration (SNA Lab)  
**Tool Used:** IIS Manager, Application Request Routing (ARR)  
**Focus:** Web farm creation, load balancing configuration, health checks, caching

---

## Tools & Technologies
- Windows (IIS installed)
- IIS (Internet Information Services)
- Application Request Routing (ARR)
- Server Farms (IIS feature)
- Health Test, Caching, Load Balance, Monitoring & Management

---

## Project Files
- `report/` (lab report / documentation)
- `assets/` (screenshots: ARR install, server farm, caching, health test, load balancing, monitoring)

---

## What’s Demonstrated
- Installing **Application Request Routing (ARR)**
- Creating a **Server Farm** (Web Farm)
- Adding backend servers to the farm
- Configuring:
  - Disk caching (and query string support)
  - Health monitoring / health tests
  - Load balancing method (e.g., Round Robin / Least Requests)
- Monitoring and management actions (viewing distribution stats, taking a server offline for maintenance)

---

## Key Learning
- How ARR enables HTTP load balancing for IIS-based web farms
- Why health checks are important to avoid routing traffic to unhealthy servers
- How caching and load balancing settings impact performance and reliability
- How to validate server farm configuration using IIS monitoring tools

---

## Screenshots
Evidence is available in `assets/`:
- `01-arr-installation.png`
- `02-create-server-farm.png`
- `03-add-servers-to-farm.png`
- `04-caching-configuration.png`
- `05-health-test-configuration.png`
- `06-load-balancing-settings.png`
- `07-monitoring-and-management.png`

---

## How to Run
1. Clone the repository:
```bash
git clone https://github.com/Sameed-333/iis-arr-load-balancer.git
```

2. Navigate to the project folder:
```bash
cd iis-arr-load-balancer
```

3. Review documentation and evidence:
- Open the report inside `report/`
- Review screenshots in `assets/`

4. Validate (high-level):
- Install ARR and create a Server Farm in IIS Manager
- Add servers to the farm and configure caching/health/load balancing
- Use Monitoring & Management to observe request distribution and server status

---

## Disclaimer
This project is for educational purposes only as part of a university SNA lab. It demonstrates IIS ARR load balancing in a controlled environment and is not intended as a complete production load balancing guide.
