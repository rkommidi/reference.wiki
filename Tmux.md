### Sessions
| Desc | Command |
| ------ | ------ |
| Start a new session | tmux |
| Start a new session with name | tmux new -s \<NAME> |
| Attach session | tmux a #  |
| Attach session with NAME | tmux attach -t \<NAME> |
| List all tmux sessions | tmux ls |
| Kill session | tmux kill-session -t \<NAME> |

Default PREFIX: Ctrl-B

### Window Handling
| Desc | Command |
| ------ | ------ |
| New Window | \<PREFIX> + c |
| Last Window | \<PREFIX> + L |
| Next Window | \<PREFIX> + n |
| Previous Window | \<PREFIX> + p |
| List all Windows | \<PREFIX> + w |
| List all Tmux Sessions | \<PREFIX> + s |
| Rename Window | \<PREFIX> + , |
| Find Window | \<PREFIX> + f |
| Kill Window | \<PREFIX> + & |

### Pane Handling
| Desc | Command |
| ----- | ------- |
| Split panes vertically | \<PREFIX> + % |
| Split panes horizontally | \<PREFIX> + " |
| Toggle last active pane | \<PREFIX> + ; |
| Swap panes| \<PREFIX> + o |
| Kill panes | \<PREFIX> + x |
| Show panes numbers| \<PREFIX> + q |
| Move pane left | \<PREFIX> + { |
| Move pane right| \<PREFIX> + } |
| Switching between panes| \<PREFIX> + ARROW_KEYS |
| Rearrange panes| \<PREFIX> + SPACE |
