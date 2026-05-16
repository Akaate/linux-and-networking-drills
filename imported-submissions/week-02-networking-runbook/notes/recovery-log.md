# Recovery Log

## Symptom
The local service stopped responding on the assigned port after one successful request.

## Checks run
- curl -i http://127.0.0.1:8000
- ss -tln | grep ':8000'

## Findings
The service was designed as a one-shot listener. After one request, nothing was listening on the port anymore.

## Action taken
Restarted scripts/start-simple-service.sh and entered the assigned port again.

## Recovery confirmation
Ran curl -i http://127.0.0.1:8000 again and confirmed a 200 OK response with the expected body.
