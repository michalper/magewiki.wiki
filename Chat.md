# Chat

![A chat answer with a generated table and citations](images/chat.jpg)

Ask about your scanned fleet in plain English — "Do we have a Klaviyo
integration?", "Who listens to the `sales_order_place_after` event?", "How
many payment modules do we have?", "Which modules have a known CVE?" — and
get an answer grounded in what's actually in the database, never a guess.

## How it answers

The agent has tools, not just a prompt: a hybrid search over module
descriptions and code (combining semantic similarity, keyword matching, and
fuzzy class-name matching), direct SQL for enumeration questions ("how
many..." or "which modules have X quality finding" goes through a real
count/filter, not top-k retrieval, since retrieval alone can't guarantee
completeness), tools for questions such as "what breaks if I remove this
module?", "which modules could we merge or drop?" or "do our stores run
different versions of the same module?", and a `read_file` tool that reads indexed source straight
from the database for exact citations.

If nothing in the database supports an answer, you get told that — not a
plausible-sounding guess. The system prompt enforces that every claim is
backed by a tool result.

## Sources

Every reply lists the specific module and file(s) its tools actually
touched while answering — including files it only looked at along the way,
not only the ones quoted in the final prose. Treat the source list as "what
evidence was available," not "what the answer is strictly built from."

Below an answer you also see how many tokens it used and what it cost. If the AI
provider refuses, for example because of a wrong API key, the chat says so.

## PM vs Dev

The toggle at the top switches response style, not retrieval: **PM** mode
answers in business language with no class names; **Dev** mode includes the
real classes, file paths, and config keys. Same facts, same citations,
different audience.
