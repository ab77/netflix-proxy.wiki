Some devices completely ignore user assigned DNS if they can access some other pre-defined public DNS address (e.g. `8.8.8.8` or `8.8.4.4`).

To get these devices to respect your overrides, simply add a static route for each of these IPs on your router to the loopback IP address `127.0.0.1`, effectively null-routing them.

Alternatively, if you have a more sophisticated router with firewall capability, you may be able to selectively block access to these IPs from specific devices only.

See, http://help.unotelly.com/support/discussions/topics/312208.