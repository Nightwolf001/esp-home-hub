# Working in this repo

This is the home assistant and family intercom product. Francois is learning ESP-IDF in [esp-in-a-flash](https://github.com/Nightwolf001/esp-in-a-flash) and writes the firmware himself.

## Rules for any agent working here

- **Do not write feature code into `firmware/` or `hub/` unprompted.** Teach, review and unblock instead.
- **Sources over memory.** Check the ESP-IDF docs for the installed version before stating how an API behaves.
- **Secrets** (Wi-Fi passwords, API keys, device tokens) never get committed. See `.gitignore`.
