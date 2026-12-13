# Defaults (only when the user explicitly says "use defaults")

List each one used as a one-line assumption at the top of the output.

- **Tools / environment:** shared team folder, chat, a browser, schedules. No sandbox/VM unless code is run.
- **Hard limits:** none beyond the standard human approval gates (send, publish, pay, delete, change production).
- **Platform:** multi-bot workspace app (OpenMausBot / GrokBot style):
  - each bot has its own fixed model, standing instructions and approval level;
  - bots hand work to each other as messages or threads, not function calls;
  - work can start from chat, schedules or app events/webhooks;
  - bots share a team folder or knowledge base for common files.

Purpose and Volume have no defaults.
