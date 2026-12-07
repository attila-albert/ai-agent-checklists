# Reading an AI-written diff

An agent can change twenty files in a minute. You do not need to read every line with the same care, but check these seven things every time.

1. **Did it stay inside the task?** List the files it touched. If you asked for a button fix and it also rewrote the router, ask why, or undo that part.
2. **What did it delete?** Removed lines are easier to miss than added ones. Look for deleted checks, error handling and comments that explained a strange choice.
3. **New secrets or URLs?** Search the diff for keys, tokens, passwords and hard-coded addresses. They belong in an `.env` file.
4. **New dependencies?** A new package is a decision. Check that it exists, is maintained, and is really needed.
5. **Did the tests change to pass?** If a test was edited in the same change, read it. Weakening a test is the fastest way to make it green.
6. **Does it run?** Ask for the test and build output. "Done" is not a result.
7. **Look at the real screen.** Try the long name, the empty list, the slow network and the phone width.
