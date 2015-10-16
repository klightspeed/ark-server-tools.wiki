GameUserSettings.ini
====================

The server will rewrite `GameUserSettings.ini` as a UCS2 file with a Byte Order Mark when characters of `\u0080` and higher need to be written to it.

When the config file is not an UCS2 file, on loading the file the ARK server will either replace characters `\x80` to `\xFF` with questionmarks, or if they are at the end of the value it will strip those characters.

Query protocol
==============

The session name is converted to UTF-8, likely by the Steam library.  It treats the session name as UCS2 and not UTF16, and as a result encodes UTF-8 codepoints for any high/low surrogate pairs, rather than the codepoint those surrogates represent.  The steam server browser appears to accept those codepoints when converting UTF8 to UTF16, interprets these as UTF16 high and low surrogates, and reconstructs the high-plane characters.  The ARK server browser treats these as separate characters.  ARKServers.net apparently errors out while processing the query response, and therefore is unable to get the name or number of players from a server with a session name such as `Hi 💩`

RCON protocol
=============

The ARK server appears to treat the string passed to it in the RCON packets as being an ASCII string, and replaces characters higher than `\u0080` with questionmarks.  This applies to the password as well, and as a result passwords with non-ASCII characters are not accepted.

User Interface
==============

The MOTD entry in the Admin Manager allows any character up to `\uFFFF` to be entered.  Characters `\U00010000` and above are replaced with questionmarks on paste.

The `Tab` command entry allows any character up to `\u00FF` to be entered.  Characters of `\u0100` and above are stripped on paste.

The font used by the game (e.g. for the broadcast window, chat window, and server browser) apparently doesn't have any characters above `\u00FF` mapped.  Characters of `\u0100` and above are represented by boxes.