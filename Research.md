
- Replicate message with original avatar, display name, and reactions (and color?)
- Replicate chunks of messages that start with replies to the message tree (and conversationally relevant messages from the next X duration? Would require an AI integration, probably needs paid access) into new thread
- Notify users of move
- Replies to replicated messages won't notify the original user, maybe mention them if that happens?
- `/collapse {message: <>}`

## Resources

- https://discord.com/developers/docs/quick-start/getting-started
- https://github.com/Talha-Ak/discord-impersonator/blob/master/src/commands/say.ts

## ChatGPT research

### 🔧 Core Discord API references  
| What you’ll need                                                                | Why it’s handy                                                                              | Link                                                                                                        |
| ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| **Start a thread from a message (`POST /channels/{id}/messages/{id}/threads`)** | REST parameters, required fields, permissions, returns.                                     | <https://github.com/discord/discord-api-docs/blob/main/docs/resources/Channel.md#start-thread-from-message> |
| **Message object**                                                              | See how replies are represented (`message_reference`), how to read existing reactions, etc. | https://github.com/discord/discord-api-docs/blob/main/docs/resources/Message.md?utm_source=chatgpt.com      |
| **Rate-Limits guide**                                                           | Bulk‐copying messages can spike traffic—this doc tells you the safe request pacing rules.   | <https://discord.com/developers/docs/topics/rate-limits>                                                    |

### 🛠️ Library-specific how-tos  
| Library                                             | Focus area                                                                              | Link                                                                                           |
| --------------------------------------------------- | --------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| **discord.js (v14) – Threads guide**                | High-level walkthrough plus code samples for creating, fetching, and archiving threads. | <https://discordjs.guide/popular-topics/threads.html>                                          |
| **discord.js – `MessageReaction` class**            | API for reading & re-adding reactions you copy over.                                    | <https://discord.js.org/docs/packages/discord.js/14.15.2/MessageReaction%3AClass>              |
| **discord.py 2.x – create a thread from a message** | Minimal example (`await message.create_thread(name="…")`).                              | <https://stackoverflow.com/questions/70476875/is-there-a-way-to-create-a-thread-in-discord-py> |
| **Pycord guide – Threads**                          | If you land on Pycord instead of vanilla discord.py.                                    | <https://guide.pycord.dev/popular-topics/threads>                                              |

### 🖼️ Re-posting messages with the original avatar & name  
| Technique                                                                                                                | Link                                                                                                                                                 |
| ------------------------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| Send the copied message through a **webhook** and override `username`/`avatar_url` so it looks like the original author. | https://stackoverflow.com/questions/64294581/how-to-make-a-webhook-to-send-a-message-with-the-avatar-and-nickname-of-the-user?utm_source=chatgpt.com |
| Discussion: letting webhooks **start** a thread (current limitation/work-around notes).                                  | https://github.com/discord/discord-api-docs/discussions/3530                                                                                         |

### ✨ Slash-command plumbing (`/collapse …`)  
| What                                                                                            | Link                                                                                    |
| ----------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| Slash-Commands FAQ & docs hub – registering commands, required OAuth scopes, permission checks. | <https://support-apps.discord.com/hc/en-us/articles/26501837786775-Slash-Commands-FAQ>  |

### 🧑‍💻 Handy deep-dives & community help  
| Topic                                                                                                                    | Link                                                  |
| ------------------------------------------------------------------------------------------------------------------------ | ----------------------------------------------------- |
| Accessing the thread created **from** its parent message (IDs are identical) – helpful when back-linking after the move. | https://github.com/Rapptz/discord.py/discussions/9664 |
| Official discord-api-docs repo – issues & discussions often have clarifications that aren’t in the static docs yet.      | <https://github.com/discord/discord-api-docs>         |
