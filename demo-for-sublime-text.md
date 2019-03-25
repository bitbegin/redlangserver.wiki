## install `lsp client` and `red-syntax` package

* `lsp client`: https://packagecontrol.io/packages/LSP
* `red-syntax`: https://packagecontrol.io/packages/Red

## clone `lsp server`:

git clone https://github.com/bitbegin/redlangserver.git -b sublime

## configure `lsp` like this:

```
{
	"clients":
	{
		"red":
		{
			"command":
			[
				"C:/ProgramData/Red/console-2019-2-24-82433.exe",
				"D:/vscode-ext/VScode-extension/server/server.red",
				"debug-on"
			],
			"scopes": ["source.red"],
			"enabled": true,
			"languageId": "red"
		},
		"rls":
		{
			"enabled": false
		}
	},
	"complete_all_chars": true,
	"only_show_lsp_completions": true,
	"log_debug": true,
	"log_server": true,
	"log_payloads": true,
	"log_stderr": true,
	"show_diagnostics_count_in_view_status": true,
	"show_diagnostics_phantoms": true
}

```