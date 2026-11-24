# Privacy and safety

These promises are the same words the app and its web page use.

- The database is a file on the person's computer. Nothing is uploaded.
- The app makes two kinds of network request and no others: a version check, which the person can turn off, and a request for public exchange rates. The version check asks the GitHub API for the latest release of the app's public repository and sends only a generic user agent with the version number. Rates come from bankofcanada.ca, and from api.frankfurter.dev for dates before 2017 or when the first is unreachable. The app downloads the whole rate series once and later only the days since it last asked. A single request for the years 1999 to 2017 goes to api.frankfurter.dev only when a transaction is dated before 2017, so that request shows the person has older transactions.
- The app contains no analytics, crash reporting or advertising.
- When an AI assistant is connected, the assistant's provider receives whatever the assistant reads. The app says so in plain words on the connect screen, in one sentence.
- Each account has a switch, on by default, that shares it with the AI assistant. An account switched off does not appear in anything the assistant can read.
- The AI can read transactions and can set categories and notes. It cannot change an amount, a date, an account or a currency. It can delete only a note it suggested that the person has not approved yet.
- Every AI change is recorded and can be undone, whichever tool made it.
- The app says it is not financial advice, and that an AI's answers can be wrong.

The app sorts your transactions into categories on your computer. Nothing about them leaves it for that.
