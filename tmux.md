# Tmux Cheat Sheet

## Installation
[Install Tmux on Ubuntu](https://go.lightnode.com/tech/install-tmux-on-ubuntu)

---

## Starting Sessions

- **Start a new session**  
  ```bash
  tmux
  ```

- **Start a new named session**  
  ```bash
  tmux new -s mysession
  ```

- **List all sessions**  
  ```bash
  tmux ls
  ```

- **Attach to an existing session**  
  ```bash
  tmux attach -t mysession
  ```

- **Detach from current session (inside tmux)**  
  Press prefix key (Ctrl+b or Ctrl+a) then d

---

## Key Bindings

### Session Management

- `prefix + d`    Detach from session
- `prefix + s`    List sessions
- `prefix + $`    Rename current session

### Window Management

- `prefix + c`    Create new window
- `prefix + n`    Move to next window
- `prefix + p`    Move to previous window
- `prefix + ,`    Rename current window
- `prefix + w`    List windows

### Pane Operations

- `prefix + %`    Split pane vertically
- `prefix + "`    Split pane horizontally
- `prefix + o`    Switch to next pane
- `prefix + x`    Close current pane