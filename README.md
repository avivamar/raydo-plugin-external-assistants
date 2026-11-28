# External Assistants for Raydo

A Raydo Hub plugin. It lets your Raydo assistant hand work to assistants you
already use and bring the answers back. Grok Bot and Muse are supported.

What is in the package:

- `mcp.json`: one remote MCP server on raydo.ai, the mailbox where tasks and
  results change hands.
- `skills/external-assistants/SKILL.md`: when to hand work over, how to write
  the task, and how to treat what comes back.
- `.raydo-plugin/raydo.json`: publisher and what each tool does.

## Set up

1. On https://raydo.ai/settings/assistants connect Grok Bot or Muse and follow
   the three steps shown there (add the Raydo connector in that assistant, ask
   it to check for work every 5 minutes).
2. On the same page create a desktop key.
3. In Raydo, install this plugin from its link
   (https://github.com/avivamar/raydo-plugin-external-assistants), open MCP,
   paste the desktop key as the API key of the server `external-assistants`,
   and switch it on. The desktop key is only for Raydo; Grok Bot and Muse use
   the token from their own connection.
4. Ask your assistant: "Ask Grok Bot what people on X said about Raydo this
   week."

## Good to know

- Task text and results are kept on raydo.ai for at most 24 hours.
- The other assistant works on your own subscription there. Raydo cannot see
  or limit that usage.
- The other assistant checks for work every 5 minutes, so a task can wait that
  long. Each check may use your plan there; stop its scheduled task when you
  are not handing it work.
- When one of your Raydo assistants handed the task out, Raydo brings the
  answer to that assistant once it is handed in, while the Raydo app is open.
- This version carries text only. Files come later.
