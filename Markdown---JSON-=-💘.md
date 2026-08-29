<img width="600" height="315" alt="markdown-json-linkedin-illustration-web" src="https://github.com/user-attachments/assets/5b25665d-224c-49b7-8ee8-b03c941d914e" />

Markdown + JSON = 💘
Er, I mean... what’s the emoji for order and productivity?

Here’s the thing.

The longer I use persistent project-state artifacts (such as Active Session or Roadmap in my Dual Hat framework), the stronger grows my conviction that prose alone simply cannot be relied upon as the source of truth.

An .md file is great for human readability... at first. Until it grows into an indecipherable skein of spaghetti—stale at best; left long enough, the rotting sets in. Old assumptions linger. Sections contradict one another.

Because, whether we like it or not, AI agents—with their brute-force grep-and-replace tendencies—simply aren’t good at maintaining the coherent, consistent, structured state of a sprawling body of text.

But fear not, I won't leave you drowning in the sea of convoluted text, grasping for solutions!
The secret ingredient is a structured JSON file with a well-defined schema, serving as the single source of truth and written to only by a dedicated writer.
The .md file then becomes its shadow/mirror for human consumption—a projection of the JSON, regenerated whenever the latter changes, never used as authoritative input by the automation.
Even if someone, or something, writes to the .md file, it never gets read as state and will be regenerated the next time its JSON changes. Alternatively, have the writer/generator flag any inconsistency, so you know something untoward is afoot.

Humans get readable documentation.
Machines get enforceable structure.
Neither format has to pretend it’s ideal for both jobs.

You’re welcome. Thank me later.