- [Visual Studio Code](https://en.wikipedia.org/wiki/Visual_Studio_Code) (VS Code) is an IDE developed by Microsoft.
- It turns out the "Copy Path" and "Copy Relative Path" keyboard shortcuts, as defined by default, don't work when the editor is focused. You need to first focus the editor on the desired file, then move the focus somewhere else (such as the terminal), and then input the keyboard shortcut.
- That's dumb, I'm gonna change that. Also, the keyboard shortcuts themselves are difficult to input, so I'll probably change that too.
- Never mind, there's an alternate input for them when the editor is focused: you input Cmd-K first.
- ### Keyboard Shortcuts I'm Memorizing:
	- `Shift-Cmd-\` - move focus to terminal tabs view.
	- `Cmd-<d-arrow>` - move focus to terminal.
	- (from panel 0): `CTRL-R` - bring up quick-pick menu for switching workspaces.
		- Use `Cmd+Enter` to open the selected workspace in a new window instead of the current window.
	- Tab management:
		- `Ctrl-Cmd-<r-arrow>` - move tab to right panel (and create one if none exists).
			- Use left arrow for left panel.
		- `Cmd-\` - duplicate current tab into a new panel.
		- `Cmd-k Shift-Cmd-<r-arrow>` - move tab to the right.
			- Use left arrow for to the left.
- ### Remote SSH
	- The Remote SSH extension allows you to use VS Code on a workspace on a remote machine.
	- #### Structure
		- You run the VS Code app on your client, and a server runs on the remote machine that does the actual work.
		- VS Code starts one server process for each version of the client app (i.e. its build commit hash) that is being used. If the app is updated, a new server (one corresponding to that version) needs to be started on the next connect.
			- Each user on the remote host also gets its own set of servers.
		- A single server process will handle multiple workspaces and windows.
		- Each server process also starts a pty process, which manages all the integrated terminals associated with that server.
		- Each window for a server gets its own "extension host" process, which is responsible for loading the extensions for that window's workspace.
			- An extension host process is a Node.js process, and each extension is a JavaScript module it loads.
			- Extensions can also start their own child processes to do heavier work, such as the Git extension running a `git` child process.
	- #### Logs
		- If you want to see logs from the Remote SSH client, you can run `>Remote-SSH: Show Log`, which will open up the "Output" tab pointed at the "Remote - SSH" channel.
		- If you want to see server logs, they are stored under `~/.vscode-server/`.
			- Every folder under `~/.vscode-server/cli/servers/` represents a different version of the VS Code server. If a new version is installed, the files/data/logs for the previous version are left around.
				- For example:
				  ```
				  ~ $ ls -1 ~/.vscode-server/cli/servers/
				  Stable-0f0d87fa9e96c856c5212fc86db137ac0d783365
				  Stable-1b6a188127eeaf9194f945eb6eb89a657e93c54c
				  Stable-5333c1dd678257d8b3d71cbd683e0923ad2d3d0d
				  Stable-661626d0e72f97806550790a98fb87116c9db825
				  lru.json
				  ```
				- `lru.json` will tell you which one folder represents the most recent server version - that's the one you should inspect:
				  ```
				  ~ $ jq . ~/.vscode-server/cli/servers/lru.json 
				  [
				    "Stable-5333c1dd678257d8b3d71cbd683e0923ad2d3d0d",
				    "Stable-661626d0e72f97806550790a98fb87116c9db825",
				    "Stable-1b6a188127eeaf9194f945eb6eb89a657e93c54c",
				    "Stable-0f0d87fa9e96c856c5212fc86db137ac0d783365"
				  ]
				  ```
			- Since each folder only represents a single server *version*, multiple server instances (e.g. you kill your server process and launch it again from the same program) using the same version will share/reuse that same folder.
			- Under a given folder, `log.txt` will show you server startup logs.
				- Specifically, those logs represent the server process's console output. Once it is running, more detailed logs go elsewhere (see below).
			- Each server instance/process also gets its own folder under `~/.vscode-server/data/logs/<timestamp>/`, where the timestamp is the time the server was started.
				- Under that folder, `remoteagent.log` is the main server log file.
				- `ptyhost.log` is the log file for the process that manages all the integrated terminals.
				- `exthost<N>/remoteexthost.log` is the log file for the "remote extension host", a single process responsible for managing extensions on the remote host.
					-
	- #### Extensions
		- Extensions can either be installed on the client machine or on the server machine.
- ### UI
	- The "workbench" refers to pretty much the whole UI, I think
	- The Activity Bar is what allows you to switch views. It looks like this:
	  ![Example of the Activity Bar](https://imgs.search.brave.com/eD-koF8OhTe7QTUFdj5bvHct4NwrD1eDmubF86d8jk8/rs:fit:860:0:0:0/g:ce/aHR0cHM6Ly9jb2Rl/LnZpc3VhbHN0dWRp/by5jb20vYXNzZXRz/L2FwaS91eC1ndWlk/ZWxpbmVzL2V4YW1w/bGVzL2FjdGl2aXR5/LWJhci5wbmc){:height 405, :width 441}