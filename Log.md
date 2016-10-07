`gulp clean ; gulp > /tmp/access.log 2>&1`

`tail -f /tmp/access.log | bunyan -o short`