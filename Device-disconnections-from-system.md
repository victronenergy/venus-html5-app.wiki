When devices are disconnected from the system the following happens in the dbus (reference [here](https://github.com/victronenergy/venus-html5-app/issues/49))

The mqtt on the other hand sends an empty message on the subs which depend on the *lost* service. Depending on the element we show either `--` for the value (in the case of numeric values) or another *default* state for the component (like disconnected for the active source).
