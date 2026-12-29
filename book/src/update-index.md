# Generate the index

On the offline network, use `update-index` to generate a registry index from the
`.crate` files.
```console
$ zerus update-index new-mirror --dl-url http://[IP]:8080
```

`--dl-url` is a base URL. zerus adds
`/crates/{prefix}/{crate}/{version}/{crate}-{version}.crate` to it. Give the server
address, not the full download template. `zerus serve` uses port 8080 by default.

Run `update-index` again each time you add crates to the mirror.
