# BESS-Guard: Asynchronous Battery Management & Safety Emulator

BESS-Guard is a high-fidelity, asynchronous Python simulation engine designed to replicate real-time safety controls, functional safety boundaries, and closed-loop thermal management within utility-scale Battery Energy Storage Systems (BESS). 

In utility-scale energy storage, **approximately 70% of the active codebase is dedicated strictly to functional safety and hazard mitigation**. This project emulates those industrial requirements by managing concurrent telemetry streams, automating multi-stage HVAC overrides, and executing deterministic hardware isolation (contactor tripping) during critical thermal events.

---

## 🛠️ Key Architectural Features

* **Asynchronous Concurrency Engine:** Built on top of Python's `asyncio` framework to handle high-frequency safety loops and telemetry ingestion streams concurrently without blocking execution.
* **Deterministic Event Processing:** Implements state-tracking mechanisms (`last_timestamp_processed`) to eliminate telemetry duplication, optimize CPU overhead, and guarantee that every sensor update is evaluated exactly once.
* **Closed-Loop HVAC Automation:** Features an automated thermal-management sub-system that dynamically transitions through multiple cooling stages (Fans -> Liquid Chiller -> Emergency Max Chilling) based on active cell thermal profiles.
* **Predictive Failure Isolation (Contactor Tripping):** Prioritizes hardware protection by executing emergency cooling overrides *before* instantly command-tripping the main DC contactors upon breaching functional safety envelopes (e.g., thermal runaway limits at 60°C).
* **Industrial Structured Logging:** Asynchronously streams active operations to line-delimited time-series logs and generates a high-severity "Black Box" incident record immediately upon containment failure.

---

## 📈 System Response & Thermal Analysis

Below is the visualized deterministic response of the BESS-Guard closed-loop controller during a severe thermal ramp stress scenario:

![BESS HVAC Response](bess_hvac_response.png)

### Architectural Insights from the Visualization:
1. **Zero Log Clutter:** Thanks to the state-filtering logic, the system scales smoothly and records transitions precisely at discrete evaluation steps (0.0 -> 0.5 -> 1.0, etc.), mimicking real-world industrial programmable logic controllers (PLCs).
2. **Pre-Trip HVAC Locking:** When the cell reaches the critical boundary, the safety engine forces the HVAC into `EMERGENCY_MAX` cooling in the exact same millisecond the trip is flagged. This models professional propagation mitigation—cooling the surrounding infrastructure even after the faulted rack is electrically isolated.

---

## 📂 Industrial Logging Schemas (JSON Outputs)

The system generates structured, production-ready outputs designed for automated post-mortem forensic engineering and time-series analysis.

### 1. Active Telemetry Stream (`telemetry_log.json`)
Logs structured operational metrics during standard and warning conditions line-by-line:

```json
{
    "timestamp": "2026-06-23T23:41:25Z",
    "bess_rack_id": "RACK_A1",
    "system_state": "WARNING",
    "metrics": {
        "cell_temp_C": 46.2,
        "cell_voltage_V": 4.1,
        "current_A": 120
    },
    "hvac_status": {
        "mode": "STAGE_2_LIQUID_CHILLER",
        "fan_speed_pct": 80,
        "chiller_flow_Lmin": 15.0,
        "cooling_fans": "ON",
        "liquid_chiller": "ON"
    },
    "contactor_status": "CLOSED"
}
```

### 2. Forensic Incident Log (`safety_events.json`)
Generated exclusively upon containment breach, capturing a full snapshot of the hardware state at the exact moment of the trip:

```json
{
    "event_id": "EVT_20260623_234128",
    "timestamp": "2026-06-23T23:41:28Z",
    "severity": "CRITICAL",
    "fault_description": "Safety envelope boundary breached. Source: CRITICAL_THERMAL_RUNAWAY",
    "automated_actions_executed": [
        "Initiated HVAC emergency cooling command (EMERGENCY_MAX)",
        "Opened Main DC Contactors (Isolated Rack_A1)"
    ],
    "snapshot_at_trip": {
        "temperature_C": 62.1,
        "voltage_V": 4.26,
        "current_A": 160
    },
    "hvac_snapshot_at_trip": {
        "mode": "EMERGENCY_MAX",
        "fan_speed_pct": 100,
        "chiller_flow_Lmin": 25.0,
        "cooling_fans": "ON",
        "liquid_chiller": "ON"
    },
    "contactor_status_at_trip": "OPEN"
}
```

---

## 🚀 Getting Started

### Prerequisites
Make sure you have Python 3.8+ and the required data science libraries installed:

```bash
pip install pandas matplotlib
```

### Execution
1. Run the asynchronous simulation framework inside your environment to stream telemetry and generate the structured JSON datasets.
2. Execute the analytics cell to parse the time-series logs and output the diagnostic performance plots (`bess_hvac_response.png`).
```
