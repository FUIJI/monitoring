# Monitoring Stack — doh-asset-ai

ระบบ monitor รวมศูนย์สำหรับ service ของโปรเจกต์ **doh-asset-ai** ที่รันเป็น Docker container
เก็บและแสดงเมตริก CPU / RAM / network / disk ทั้งระดับ **ต่อ container** และ **ระดับเครื่อง (host)**
โดยไม่ต้องแก้โค้ด service เดิมเลย

> สถานะปัจจุบัน: **เฟส 1 (core stack)** — ดู [Roadmap](#roadmap) สำหรับเฟส 2

---

## สถาปัตยกรรม

```
[ Docker containers ]         [ node-exporter ]  ← เมตริกระดับเครื่อง (host)
        │                            │
        ▼                            ▼
   [ cAdvisor ] ──────┐      ┌───────┘
                      ▼      ▼
                 [ Prometheus ]  ← scrape ทุก 15s, เก็บย้อนหลัง 15 วัน
                      │
                      ▼
                  [ Grafana ]    ← dashboard (พอร์ต 3002)
```

| Service | Image | หน้าที่ | พอร์ต (host) |
|---|---|---|---|
| `monitoring-prometheus` | `prom/prometheus` | scrape + เก็บ time-series (retention 15 วัน) | **9091** → 9090 |
| `monitoring-grafana` | `grafana/grafana` | dashboard / visualization | **3002** → 3000 |
| `monitoring-cadvisor` | `gcr.io/cadvisor/cadvisor` | เมตริกต่อ container (CPU/RAM/net/disk) | ภายในเท่านั้น |
| `monitoring-node-exporter` | `prom/node-exporter` | เมตริกระดับเครื่อง (host) | ภายในเท่านั้น |

ทั้ง 4 service อยู่บน external network **`doh-asset-ai`** (network เดียวกับ backend/redis/postgres)
ทำให้ Prometheus scrape service อื่นด้วยชื่อ container ได้ และรองรับการต่อ exporter เพิ่มในเฟส 2

> ⚠️ พอร์ตถูกเลือกให้เลี่ยงการชน: `3000` = open-webui, `9090` = rdd-ml-backend

---

## การเข้าใช้งาน

| ระบบ | URL | Login |
|---|---|---|
| **Grafana** | http://<host-ip>:3002 | `admin` / รหัสใน [`.env`](.env) |
| **Prometheus** | http://<host-ip>:9091 | — |

Dashboard ที่ติดตั้งอัตโนมัติ:
- **Cadvisor exporter** — CPU/RAM/network/disk แยกราย container (เห็น doh-asset-ai ทุกตัว)
- **Node Exporter Full** — สุขภาพเครื่องรวม (CPU/RAM/disk/network/load)

---

## คำสั่งใช้งาน

```bash
cd /home/doh2ai/docker/backend/monitoring

docker compose up -d          # เริ่มระบบ
docker compose ps             # ดูสถานะ
docker compose logs -f grafana   # ดู log
docker compose restart        # restart ทั้งหมด
docker compose down           # หยุด (ข้อมูลยังอยู่ใน volume)
docker compose down -v        # หยุด + ลบข้อมูลทั้งหมด (ระวัง!)
```

### เปลี่ยนรหัสผ่าน Grafana
รหัสใน env จะมีผล **เฉพาะตอนสร้าง container ครั้งแรก** เท่านั้น หากเปลี่ยนทีหลังต้อง reset ด้วยมือ:

```bash
# 1) แก้ค่า GRAFANA_ADMIN_PASSWORD ใน .env
# 2) reset ให้ตรงกับค่าใหม่
PW=$(grep '^GRAFANA_ADMIN_PASSWORD=' .env | cut -d= -f2-)
docker exec monitoring-grafana grafana cli admin reset-admin-password "$PW"
```

---

## โครงสร้างไฟล์

```
monitoring/
├── docker-compose.yml                     # นิยาม 4 service + network + volumes
├── .env                                   # GRAFANA_ADMIN_PASSWORD (อย่า commit)
├── README.md
├── prometheus/
│   └── prometheus.yml                     # scrape config (มี target เฟส 2 comment ไว้)
└── grafana/
    └── provisioning/
        ├── datasources/prometheus.yml     # datasource (uid=prometheus)
        └── dashboards/
            ├── dashboards.yml             # provider config
            ├── cadvisor.json              # Grafana dashboard #14282
            └── node.json                  # Grafana dashboard #1860
```

**ข้อมูลถูกเก็บใน named volume:** `monitoring_prometheus_data`, `monitoring_grafana_data`
(อยู่รอด `docker compose down` — จะหายก็ต่อเมื่อใช้ `down -v`)

---

## Verify ว่าระบบทำงาน

```bash
# targets ต้อง UP ทั้งหมด (cadvisor / node / prometheus)
curl -s http://localhost:9091/api/v1/targets \
  | python3 -c "import sys,json;[print(t['labels']['job'],t['health']) for t in json.load(sys.stdin)['data']['activeTargets']]"

# ตรวจว่าเห็น container ของ doh-asset-ai จริง
curl -s http://localhost:9091/api/v1/query \
  --data-urlencode 'query=count by (name) (container_memory_usage_bytes{name=~"doh-asset-ai.*|celery_worker|redis|minio"})'
```

---

## Service ที่ถูก monitor

ครอบคลุม container ทั้งหมดของโปรเจกต์:

| Container | บทบาท |
|---|---|
| `doh-asset-ai-backend-aws-backend-1` | FastAPI backend หลัก |
| `celery_worker` | background task (queue: joba, jobb) |
| `redis` | broker / cache |
| `doh-asset-ai-postgres-db-1` | ฐานข้อมูล PostGIS |
| `doh-asset-ai-frontend-staging` | frontend |
| `doh-asset-ai-backend-ml-*` | ML pipeline (api, worker-joba, worker-jobb, redis) |
| `minio` | object storage |

> เฟส 1 เห็นเมตริกระดับ container (CPU/RAM/net/disk) ของทุกตัวผ่าน cAdvisor
> ส่วนเมตริกภายใน service (query time, queue length ฯลฯ) จะเพิ่มในเฟส 2

---

## Roadmap

### ✅ เฟส 1 — Core stack (เสร็จแล้ว)
Prometheus + Grafana + cAdvisor + node-exporter — เมตริกระดับ container + host

### ⬜ เฟส 2 — Deep metrics + Alerting
- `redis_exporter` — memory, hit/miss, ops/sec
- `postgres_exporter` — connections, query time, locks, DB size
- `celery-exporter` — task success/fail, queue length
- `minio` — เปิด metrics endpoint ในตัว (แค่เพิ่ม scrape)
- FastAPI `/metrics` — request rate, latency, error rate (ต้องเพิ่ม `prometheus-fastapi-instrumentator` ในโค้ด backend)
- **Alerting** → LINE / Telegram (Grafana alert หรือ Alertmanager)

> target ของเฟส 2 ถูก comment เตรียมไว้แล้วใน [`prometheus/prometheus.yml`](prometheus/prometheus.yml)

---

## หมายเหตุด้านความปลอดภัย

- พอร์ต **3002 (Grafana)** และ **9091 (Prometheus)** เปิดออกทุก interface — ตั้งรหัส Grafana ให้แข็งแรง
- Prometheus **ไม่มี auth** ในตัว หากไม่ต้องการให้เข้าถึงจากภายนอก แนะนำ:
  - เปลี่ยน port mapping เป็น `127.0.0.1:9091:9090` / `127.0.0.1:3002:3000`, หรือ
  - วางหลัง reverse proxy (nginx) ที่มีอยู่แล้วบนเครื่อง
- ไฟล์ [`.env`](.env) มีรหัสผ่าน — อย่า commit เข้า git
