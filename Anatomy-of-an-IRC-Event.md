## Server strings

Information from the IRC server comes in lines of humanly readable text.

    :nickname!~ident@some.address.net PRIVMSG #channel :Hello world!

dialect *parses* those and populates an `IRCEvent` struct, with members containing discrete bits of information gleaned from the server line. It essentially picks those out and sorts them for easier use. Importing projects don't have to deal with the raw server strings directly; instead they deal with the event structs passed to them. It is an abstraction layer.

## Layout

```d
struct IRCEvent
{
    Type type;
    string raw;
    IRCUser sender;
    IRCUser target;
    string channel;
    string content;
    string aux;
    string tags;
    uint num;
    int count;
    int altcount;
    long time;
    string errors;

    version(TwitchSupport)
    {
        string emotes;
        string id;
    }
}
```

```d
struct IRCUser
{
    string nickname;
    string ident;
    string address;
    string account;
    long updated;
    Class class_;

    version(TwitchSupport)
    {
        string displayName;
        string badges;
        string colour;
    }
}
```

### Member descriptions

The `dialect.defs.IRCEvent`:
* `type`, or of what *kind* an event is. There is a big table of several hundred total types of events, though most are never really encountered. Event types include things like `CHAN` for channel messages, `QUERY` for private messages, `NICK` for when someone changes their nickname, `TOPIC` when someone chages topic, etc.
* `raw`, or a copy of the raw server string. This is kept not only for debugging purposes, but because most other string members are *slices* of the raw string.
* `sender`, an `IRCUser` representing the person from whom the event originated. As an implementation detail this can be a user on the server you're connected to, or the server itself (despite it being an `IRCUser`).
* `target`, likewise an `IRCUser` though representing the target of the event, where such makes sense.
* `channel`, or in which channel the event took place, where applicable. It can also refer to which channel an event is targeted towards, such as the target of an `INVITE`. In either case it is always a channel, and it will be empty if the event doesn't really relate to any channel, such as a private message `QUERY`.
* `content`, or the main body of an event. For instance, in a `CHAN` or `QUERY` event this is the message sent. In a `KICK` event, it is the reason given.
* `aux`, or simply auxiliary information pertaining to the event. In a `CHANMODE` event where someone changes the `MODE` of something in a channel, `content` may house the *address mask* of a user, leaving `aux` to contain the mode change itself, such as `+o` for giving someone channel operator status.
* `tags`, or the **IRCv3** tags\[1\] that accompany the message. These are prepended before the actual server strings on some servers; mainly Twitch, where they contain information about events like hostings and subsciptions.
* `num`, or the numeric value of a `NUMERIC` type. Some types don't come in easy human-readable text but rather as a three-figure number, which we parse into something that *is* readable and easy to reason about. The number itself remain in the `num` member.
* `count`, or a general counter in the context of the event type. On Twitch servers, this can be the number of months in a resub.
* `altcount`, or just a second, alternative `count`.
* `time`, or simply a timestamp of when the event triggered.
* `errors`, or a string with whatever errors were encountered during parsing. In a normal build these are also printed out as they are encountered mid-parsing, but they are also always stored here for other use.
* `emotes` (version `TwitchSupport`), or a listing of which Twitch emotes are present in the content string.
* `id` (version `TwitchSupport`), or the alphanumerical *id* of the message on Twitch servers.

The `dialect.defs.IRCUser`:
* `nickname`, simply the nickname of the user in question.
* `ident`, or the Identification protocol (`IDENT`) identifier of the user. The server doesn't have one but all other users do.
* `address`, or either the hostname or IP of the sender, depending on availability. All users have this, though some network services like `NickServ` may have theirs artificially changed. Some servers also provide *cloaks* that mask your real address, to provide anonymity and to show affiliation with projects. If the `IRCUser` is the server, the server's address is stored here, and the nickname is blank.
* `account`; what *services account* the user is logged on as. It is the main way for the bot to uniquely identify people.
* `lastWhois`, or the timestamp when this user was last the target of a server `WHOIS` query.
* `class_`, or what classifier the user has. It can be `anyone`, which is just anyone. It can also be `whitelist`, `blacklist`, `admin` -- or the special case `special`, where the user is a network service, a member of staff, an administrator, or someone else closely related to the IRC server (based on their address). Services are things like the nickname registration services `NickServ`, `AuthServ` and `Q`.
* `displayName` (version `TwitchSupport`), the *display name* of the user. On Twitch servers users may have an alternative representation alongside their nicknames, even if it's just the same but cased. This is stored here.
* `badges` (version `TwitchSupport`), or what Twitch "badges" a user has.
* `colour` (version `TwitchSupport`), or what colour the sender name should be printed in. This is another thing on Twitch servers, where users are assigned an RGB username colour.

### Slices

With some exceptions, all string members are *slices* of the `raw` string. A string is an array of characters; simply put, some row of characters in the computer memory. A slice is *part* of an array, with different starting points and stopping points, but still of the same array in memory. The immediate benefit of using slices as opposed to making a new array copy for each string member is performance. There's only ever that one array allocated, and the string members simply point at different parts of it. There is a very well-written chapter on slices in the **Programming in D book**\[2\] by Ali Cehreli, and it's freely available on the web.

\[1\]: http://ircv3.net/specs/core/message-tags-3.2.html

\[2\]: http://ddili.org/ders/d.en/slices.html