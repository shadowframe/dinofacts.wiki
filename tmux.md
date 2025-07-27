https://go.lightnode.com/tech/install-tmux-on-ubuntu


# Start a new session
tmux

# Start a new named session
tmux new -s mysession

# List all sessions
tmux ls

# Attach to an existing session
tmux attach -t mysession

# Detach from current session (inside tmux)
# Press prefix key (Ctrl+b or Ctrl+a) then d

***

# Session Management
prefix + d    # Detach from session
prefix + s    # List sessions
prefix + $    # Rename current session

# Window Management
prefix + c    # Create new window
prefix + n    # Move to next window
prefix + p    # Move to previous window
prefix + ,    # Rename current window
prefix + w    # List windows

# Pane Operations
prefix + %    # Split pane vertically
prefix + "    # Split pane horizontally
prefix + o    # Switch to next pane
prefix + x    # Close current pane