Place your favorite functions here!

### geometry_time
Shows the time. Refreshed the prompt every 15 seconds.

```zsh
geometry_clock() { date -u +"[%H:%M]" }   # render the time
TMOUT=15; TRAPALRM() { geometry::prompt } # rerender the prompt every 15 seconds
```