# How does it work?
It's quite simple
## 1. Type detection.

| Type | ID | notes |
|------|----|-------|
| information | 1 |  |
| *be information | 12 | used for classification |
| *q question | 2 |  |
| *rly question | 21 |  |
| *why question | 22 | uses classification for deduction |
| request | 3 | **full** support for EV3 only. |
| *hi | 101 | Technical - for NLP only |

## 2. Command processing
#### a) type 1 and 12
1. Save in the database `db1.txt`
2. Send to synonyme system
3. If 12 save in classification database.

***__Sorry, WIP__***
