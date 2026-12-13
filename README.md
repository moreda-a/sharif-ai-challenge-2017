# Sharif AI Challenge 2017 · Team DOS

**Fourth place in the main competition**

The [Java client](AIC17Client/src/client/AI.java) registers two processors. The active one, `pro1`, delegates each turn to [`Processor_base`](AIC17Client/src/moreda/processors/Processor_base.java). It evaluates strategies and passes the selected orders back to the game.

Start with [`Strategy_base`](AIC17Client/src/moreda/strategies/Strategy_base.java) for the decision rules and [`Plat`](AIC17Client/src/moreda/Plat.java) for the game state. A live match requires the 2017 server and client protocol.

Other seasons · [2016](https://github.com/moreda-a/sharif-ai-challenge-2016) · [2018](https://github.com/moreda-a/sharif-ai-challenge-2018) · [2019](https://github.com/moreda-a/sharif-ai-challenge-2019)
