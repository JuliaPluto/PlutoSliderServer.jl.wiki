Here are some random tips that Fons found useful:

## `htop`

When you use `htop` for monitoring, press F5 for tree view. This will bundle all notebook (child) processes under the server process.

## Total memory
The following command gives the total RAM usage of all PSS-related processes (thx gpt):

```shell
pstree -p $(pgrep -f pluto-slider-server.jl) | grep -oP '\(\d+\)' | grep -oP '\d+' | xargs ps -o rss= -p | awk '{sum+=$1} END {print sum/1024 " MB"}'
```

## Uptime checkers
You can use an uptime checker to automatically test if your server is working. DigitalOcean uptime, kuma, and betterstack work great. You can configure these services to email you when the server breaks.

This only checks if the index page of the server is working. I haven't set up 


## Betterstack
Fons uses Betterstack.com (Live Tail) for monitoring one project and it works really well. By default, betterstack will not consume any logs from Julia though. 

See https://github.com/biaslab/BMLIP-colorized where I documented how I set this up.

