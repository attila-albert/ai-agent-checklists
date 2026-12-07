# Before you hand a task to an AI coding agent

Coding agents are good at doing exactly what you asked. Most bad sessions start with a vague ask. Run through this list before you press Enter.

## The task

1. **One outcome per task.** "Add a sign-up form that saves to the database" beats "improve the onboarding".
2. **Say what done looks like.** A sentence you could check by hand: "the form shows an error under the email field when the address is invalid".
3. **Name the files or screens** it should touch, and the ones it must leave alone.
4. **Give one example** of the input and the output you expect.

## The guardrails

5. **Make a checkpoint first** (a Git commit or your tool's undo point) so you can roll back in one step.
6. **Keep secrets out of the chat.** Put keys in an `.env` file the agent can use but never prints.
7. **Ask for a plan before code** on anything bigger than a small fix, and read it.

## The check

8. **Ask it to run the tests** or the app and show you the result, not just say "done".
9. **Look at the real screen.** Open the page, click the button, try the long name and the empty field.
10. **Read the diff** before you keep it. If you cannot explain a change, ask why it is there.
