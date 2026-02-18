# IDS Lab with Suricata, Elasticsearch, and Kibana

This is a small lab environment to demonstrate a working **Intrusion Detection System (IDS)** using **Suricata**, **Elasticsearch**, and **Kibana**, running in Docker. The lab is designed for testing and learning purposes and is Mac M1 compatible.

---

## Project Structure

```
ids-lab/
 ├─ docker-compose.yml
 ├─ suricata/
 │    ├─ suricata.yaml        # Suricata configuration
 │    └─ local.rules          # Test IDS rules
 ├─ logs/                     # Optional: sample JSON logs
 ├─ screenshots/              # Screenshots of alerts and dashboard
 └─ README.md
```

---

## Requirements

- Docker and Docker Compose installed
- MacOS or Linux (Mac M1 tested)

---

## How to Run

1. Start the lab:

```
docker compose up -d
```

2. Generate traffic from the `attacker` container:

```
docker exec -it attacker bash
ping -c 3 elasticsearch
curl http://elasticsearch:9200
nmap -sS elasticsearch
```

3. Suricata will capture the traffic and generate alerts.

---

## View Logs

- Alerts are saved in `logs/eve.json` (or `eve_sample.json` for GitHub):

```
cat logs/eve.json | jq 'select(.event_type=="alert") | {
  timestamp,
  alert:.alert.signature,
  category:.alert.category,
  severity:.alert.severity,
  src_ip,
  src_port,
  dest_ip,
  dest_port,
  proto,
  flow_id
}'
```

- Shows all alert details captured by Suricata.

---

## Dashboard

- Open Kibana: `http://localhost:5601`
- Create an index pattern for Suricata logs: `suricata-*`
- Use **Discover** to explore alerts or create a **Dashboard**.
- Screenshots in `screenshots/` show example alerts and the dashboard view.

---

## Notes

- On MacOS, Suricata cannot sniff the host network, so traffic is generated **between containers**.
- IPv6 addresses or some fields may look unusual due to Docker virtual networking — this is normal for this lab.
- `logs/` may be empty in the repo; you can generate logs locally by running traffic as described.

---

## License

This project is for learning purposes. Feel free to fork and modify.
