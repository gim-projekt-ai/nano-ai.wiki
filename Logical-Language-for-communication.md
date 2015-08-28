# The Logical Language Used To Communicate With The AI 
It was decided to simplify it, although it'll be used only by NLP and curious. NLP is nearly ready and we've already had success with talking to it.

### Examples
| English | LL |
|---------|-----------|
|Flowers are green|flower() *be() green()|
|I eat slowly a red apple|*i() eat(slow) apple(red)|

### Marks
Marks indicate a special meaning

| Mark | Meaning |
|------|---------|
| *q | Question for a part of the sentence replaced by it |
| *i | The person who is talking to the AI. Infos with it are temporary |
| *and | __Doesn't work__ Indicates logic. The sentence with it has 7 elements instead of 3 |
| *then |  __Doesn't work__ Please see issue #6 |
| *nor | __Doesn't work__ |
| *xor | __As above__ |
| *not | A special property (put in bracket) that negates the element |
| *why | A special question |
| *rly | Yes/no question. |

### Important Notes
The NLP is still basic, so questions are sometimes restricted to odd forms, for example:

In sentence `x eats y`, question `how eats x` the answer is `y does`. This occurs due to hard-coded question tags in nanoai-libs/convert_new.
