# CHG-3: έλεγχος οριακών τιμών DMN change_routing v1

30/12/2026, τοπικό Camunda 8 Run 8.10.13, αξιολόγηση της v1 (key 2251799813704565) μέσω REST API. 18/18 PASS.

| changeType | riskScore | route | reason | Έλεγχος |
|---|---|---|---|---|
| standard | 1 | PRE_APPROVED | STANDARD_LOW_RISK | PASS |
| standard | 2 | PRE_APPROVED | STANDARD_LOW_RISK | PASS |
| standard | 3 | CAB | STANDARD_MEDIUM_RISK | PASS |
| standard | 4 | CAB | STANDARD_MEDIUM_RISK | PASS |
| standard | 6 | DUAL | HIGH_RISK | PASS |
| standard | 9 | DUAL | HIGH_RISK | PASS |
| normal | 1 | CAB | NORMAL_CHANGE | PASS |
| normal | 2 | CAB | NORMAL_CHANGE | PASS |
| normal | 3 | CAB | NORMAL_CHANGE | PASS |
| normal | 4 | CAB | NORMAL_CHANGE | PASS |
| normal | 6 | DUAL | HIGH_RISK | PASS |
| normal | 9 | DUAL | HIGH_RISK | PASS |
| emergency | 1 | CAB | EMERGENCY_CAB | PASS |
| emergency | 2 | CAB | EMERGENCY_CAB | PASS |
| emergency | 3 | CAB | EMERGENCY_CAB | PASS |
| emergency | 4 | CAB | EMERGENCY_CAB | PASS |
| emergency | 6 | DUAL | HIGH_RISK | PASS |
| emergency | 9 | DUAL | HIGH_RISK | PASS |
