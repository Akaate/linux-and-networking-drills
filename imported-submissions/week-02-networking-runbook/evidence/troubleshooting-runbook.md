#Wrong port testing
This command curl -i 127.0.0.1:8999 was run to test the wrong port (8999) deliberately.


#Service was started 
The command curl -i 127.0.0.1:8000 was run with the correct port and it was successful.

The above command was re-run and it failed.

Even if it was the same command, it failed because the one-shot listener already handled the above coomand.

Hence the service was restarted,command was re-run and the troubleshooting was completed.
