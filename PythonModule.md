Shoebot can also work inside any Python script. Here's a quick example of how to invoke it:

```python
import shoebot
bot = shoebot.create_bot(outputfile="output.svg")
bot.size(640, 480)
bot.rect(10, 10, 100, 100)
bot.finish()
```

Existing `.bot` scripts can also be run this way: 

```python
import shoebot
bot = shoebot.bot(outputfile="output.svg")
bot.run("helloworld.bot")
```