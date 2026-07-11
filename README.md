# Logistics Optimizer API

This repository now contains a backend-only FastAPI service for CP-SAT-based logistics optimization. It is designed for direct use by an n8n workflow via HTTP requests.

## What it provides

- `GET /health` for basic service health checks
- `POST /optimize` for optimization requests sent from n8n
- Pydantic validation for incoming JSON payloads
- Google OR-Tools CP-SAT based solving
- Stable JSON responses for automation workflows

## Local development

1. Create and activate a virtual environment
   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   ```
2. Install dependencies
   ```bash
   pip install -r requirements.txt
   ```
3. Start the API
   ```bash
   uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
   ```

## Example request

```bash
curl -X POST http://localhost:8000/optimize \
  -H 'Content-Type: application/json' \
  -d '{
    "plants": [{"plant_id": "PLANT-NYC", "name": "New York", "latitude": 40.7128, "longitude": -74.0060, "pcs": [{"pc_id": "PC-1", "serial_number": "SN-1", "pc_type": "STANDARD", "specs": {"cpu": "i5", "ram_gb": 16, "storage_gb": 512}, "status": "AVAILABLE"}]}],
    "transfers": [{"transfer_id": "TR-1", "employee_id": "EMP-1", "name": "Alice", "department": "IT", "source_plant_id": "PLANT-NYC", "destination_plant_id": "PLANT-NYC", "required_pc_type": "STANDARD", "transfer_date": "2026-08-01", "special_requirements": []}],
    "policy": null
  }'
```
