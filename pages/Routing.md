- [Routing](https://en.wikipedia.org/wiki/Routing) is the process of selecting where to send a packet on each hop it traverses to get from an origin to a destination.
- Each node in a network typically uses [routing tables](https://en.wikipedia.org/wiki/Routing_table) to decide what the next hop is for a given packet.
- There are three routing tables built into the Linux kernel:
	- `local`: maintained by the kernel, usually contains routes for local IP addresses.
	- `main`: the default table that user-defined routes get written to.
	- `default`: empty by default, reserved for post-processing if no matching route is found in `local` or `main`.
- Note that each network namespace has its own routing tables.
- The kernel also has routing policy rules that determine for a given packet, which routing table it should be matched against.
	- Note that each network namespace also has its own routing policy rules.
- Each table contains a list of routes.
- A single route must specify at a minimum:
	- A destination prefix matching condition, such as `10.0.2.0/24` (match all packets destined to an IP address starting with `10.0.2`).
	- A forwarding action, either to a next hop IP address (e.g. `192.168.1.1`) or to an output network interface (e.g. `eth0`).
- You can interact with Linux kernel routing tables with [`ip route`](https://man7.org/linux/man-pages/man8/ip-route.8.html):
	- List the names of all tables that hold routes:
	  ```
	  ip -d route show table all | grep -Po 'table \K[^\s]+' | sort -u
	  ```
	- List routes in a table:
	  ```
	  ip route show table <my_table>
	  
	  # Example:
	  ip route show table main
	  ```
	- Get the route that would be used for a destination IP address:
	  ```
	  ip route get <ip>
	  
	  # Example:
	  ip route get 8.8.8.8
	  ```
	- Add a route to a table:
	  ```
	  ip route add <dest_prefix> via <gateway_ip> table <my_table>
	  
	  # Example
	  ip route add 10.0.2.0/24 via 192.168.1.1 table main
	  ```
		- Change `add` to `del` to delete a route from a table.
- And you can interact with Linux kernel routing policy rules with [`ip rule`](https://man7.org/linux/man-pages/man8/ip-rule.8.html):
	- List all rules:
	  ```
	  ip rule show
	  ```
	- Add a rule that matches on destination IP address:
	  ```
	  ip rule add to <ip> lookup <my_table>
	  
	  # Example:
	  ip rule add to 192.168.1.200 lookup main
	  ```