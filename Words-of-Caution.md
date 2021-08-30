# Words of Caution Regarding the CLI

1. Treat you machine like its always logged into an org, even when you are not using the CLI
1. All processes on your machine that can execute a terminal command can execute CLI commands
1. Refresh and access tokens are easily extracted using the CLI and can be restored on another machine using the CLI
1. Valid access tokens are not tracked via login history
1. MFA will not mitigate use of a valid access token