# is_host

CMF provides an `is_host` trigger to check if the current country is controlled by the host player.

```
if = {
	limit = {
		is_host = yes
	}
	# This will run if the country is controlled by the host
}
```

This always evaluates to yes in singleplayer.
