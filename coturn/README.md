# coturn

Helm chart for [coturn](https://github.com/coturn/coturn) TURN and STUN server.

## Testing

The chart includes a Helm test that starts `turnutils_peer` and sends UDP TURN
relay traffic with `turnutils_uclient`:

```shell
helm test coturn --namespace coturn
```

The test uses the first entry from `users` when long-term credentials are enabled.

## Parameters

**This section is generated using metadata from [values.yaml](values.yaml)!**
