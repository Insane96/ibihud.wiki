# Multiplayer

The mod must be installed **on both the server and the client**.

The items and blocks that enable infos are defined by tags. In multiplayer the server sends its tags to the client, replacing the client's ones, so if the server doesn't have the mod its tags are empty and no info is ever shown.

* **Client with the mod, server without it**: you can still join, but a warning is shown in chat on login and no info is shown.
* **Client without the mod, server with it**: you can join normally, you just don't see the HUD.

The HUD toggles in the [[Configuration]] are client-side, while which items and blocks enable each info is decided by the server, see [[Datapacks]].
