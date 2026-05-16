#Healthy state explanation

"The ss output showed a listener on my assigned port(8000). That proves a process was listening locally. It does not prove that the HTTP response body was correct, so I used curl next."


##Local Service Troubleshooting

How I identified my assigned port

Each student was assigned a port in the range 8000-8020.
I chose port 8000.

To verify no one else was using it I ran:
ss -lntp | grep 8000

If nothing returned the port was free.
If something returned it would show what process was using it.

Evidence: evidence/port-selection.txt


##How i started the local service
Navigate to the scripts folder:
cd /week02-submissions/akaate-networking-runbook/scripts

Make the script executable:
chmod +x start-simple-service.sh

Run the script:
./start-simple-service.sh

Type the port when asked:
Enter your assigned port (8000-8020): 8000

Ready to serve one request on port 8000
After one request the script will stop


The service is now listening. Open a second terminal to test it.

curl -i http://127.0.0.1:8000
Expected healthy output:
HTTP/1.1 200 OK
Content-Type: text/plain
Connection: close

Week 2 simple service is running on port 8000

I also confirmed the port was listening before curling:
ss -lntp | grep 8000

Expected output:
LISTEN  0.0.0.0:8000  users:(("nc",pid=XXXXXX))

This proves nc is running and the port is open.

Evidence: evidence/local-healthy-checks.txt


## SECTION 4: How I recognised the wrong port failure

I tested connecting to a port the service was NOT running on:
curl -i http://127.0.0.1:8999

Output:
curl: (7) Failed to connect to 127.0.0.1 port 8999: Connection refused


Diagnosis:
- Error 7 means nothing is listening on that port
- The port is closed
- This is a wrong port failure not a service failure
- The service itself was fine on port 8000

Difference from healthy:
Right port  → HTTP 200 OK
Wrong port  → curl error 7, connection refused

Evidence: evidence/local-failure-checks.txt


How I recognised the service-not-running failure

I stopped the service then tried to connect:
curl -i http://127.0.0.1:8000

Output when service not running:
curl: (7) Failed to connect to 127.0.0.1 port 8000: Connection refused

Output when service ran once and stopped:
curl: (56) Recv failure: Connection reset by peer

Diagnosis:
- Error 7 = port completely closed, nothing ever ran
- Error 56 = something ran but closed the connection mid-way
- Both confirm the service is not available
- Fix = run the script again

## SECTION 3: How I proved the healthy state

In a second terminal while the service was running I ran:



## Public Endpoint Investigation

### Healthy HTTPS (example.com)
DNS resolved, TLS certificate valid, HTTP 200 returned.
Full path completed successfully end to end.

### Plain HTTP (neverssl.com)
No TLS involved. Traffic is unencrypted.
Still returns 200 but no padlock, no security.

### Redirect (httpbin.org/redirect/1)
Server returned 302 sending browser/curl elsewhere.
curl -iL follows the redirect automatically.


### DNS Failure (does-not-exist.invalid)
Failed before even connecting.
Domain doesn't exist - DNS couldn't resolve it.





