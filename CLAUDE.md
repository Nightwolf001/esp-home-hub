# Working in this repo

This is the home assistant and family intercom product: ESP-IDF room terminal firmware in `firmware/` and the Node hub in `hub/`. The dev-factory builds tasks here; Francois's ESP-IDF course is [esp-in-a-flash](https://github.com/Nightwolf001/esp-in-a-flash).

## Rules for any agent working here

- **Sources over memory.** Check the ESP-IDF docs for the installed version before stating how an API behaves.
- **Secrets** (Wi-Fi passwords, API keys, device tokens) never get committed. See `.gitignore`.
