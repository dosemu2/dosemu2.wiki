**Important: This is still a WiP (Work in Progress)**

Here comes a brain dump of windowed / full-screen modes for different use cases. I see two classes of programs. One where the aspect ratio is important like productivity applications (WYSIWYG) and others where it is not or less important like demos, games, and video player.

| Mode        | Scaling | Aspect ratio | SLD | X   | Use case |
| ----------- | ------- | ------------ | --- | --- | -------- |
| windowed    | no      | fixed        |     |     | productivity apps |
| windowed    | 2x      | fixed        |     |     | demos, games, video player |
| windowed    | yes     | fixed        | yes |     | productivity apps |
| windowed    | yes     | scaled up    |     | yes | demos, games, video player |
| full-screen | no      | fixed        |     |     | productivity apps |
| full-screen | yes     | fixed        |     |     | productivity apps |
| full-screen | yes     | scaled up    | yes | yes | demos, games, video player |

The SDL / X column should list what is currently supported. An empty fields needs still to be verified.
