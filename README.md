# laptop

Joins an Ubuntu laptop to my family's Tailscale network. In Terminal:

```
wget -qO- https://tooming.github.io/laptop | sh
```

It asks for a name, installs [Tailscale](https://tailscale.com) with its official installer and prints a sign-in link. There is no password or key in it: a laptop joins only when the network's owner signs in. The script is [`index.html`](index.html).
