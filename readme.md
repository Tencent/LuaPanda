#LuaPanda

[Project introduction] (. /Docs/Manual/feature-introduction.md)	 | [Quick Trial Guide] (. /Docs/Manual/quick-use.md) | [Debugger Access Guide](. /Docs/Manual/access-guidelines.md) | [real machine debugging](. /Docs/Manual/debug-on-phone.md) | [Other debugging capabilities](. /Docs/Manual/common-functions.md) | [Upgrade Instructions](. /Docs/Manual/update.md) | [FAQ](. /Docs/Manual/FAQ.md)

More documents

[All documents](. /Docs)

# Characteristics

+ Support commonly used code completion, code snippet, definition jump, generate comments, symbol list and other functions

+ Support single-step debugging, breakpoint debugging, conditional breakpoint, and co-process debugging

+ Support lua5.1 - 5.4, win/mac platform, support slua/xlua/slua-unreal and other frameworks

+ Support REPL: You can monitor and run expressions at breakpoints and return execution results.

+ The hook frequency can be automatically adjusted according to the density of breakpoints, which has better efficiency.

+ Support attach mode, and you can establish a connection at any time during lua operation.

+ Use lua / C dual debugging engine. The lua part can be sent dynamically to avoid the inability to debug after packaging. Part C is highly efficient and suitable for debugging during the development period.

+ Support multi-target debugging, which can debug multiple lua processes at the same time.

# Recent updates

Version 3.2.0 cannot run on VSCode 1.82 because the dependency library is too old. You can update 3.3.0 to solve this problem. For details, see #171

+V3.3.0

+ Fixed the problem of plug-in execution errors under VSCode 1.82

+ lua 504 under mac arm / win x64 has supported chook. There is no machine testing on other platforms, so there is no libpdebug library. If necessary, you can package the plibdebug library by yourself, or you can mention mr.

+ Updated the mr between versions

+ #108 When the debugging start is relatively late, the co-process that has been created cannot be debugged / the debugging stack is interrupted when it encounters the c function.

+ #114 Fix the bug that when there is a C function in the debugging stack, the variable of the monitoring is obtained incorrectly

+ #109 Unable to dynamically attach to debug

+ #139 made an error caused by inconsistent default behaviour of luasocket sock:receive() under 5.4.3

+ #152 launch.json Startup parameter program path with space will fail to start

+ Because the dependent library version is too old to be compatible with the new version of VSCode, the export symbol has been deleted for the code prompt function.

+V3.2.0

+ Code prompts support case-insensitive, and the corresponding symbols can be prompted regardless of the case.

+ Support multi-target, which can start multiple different port debugging terminals in a VSCode panel and connect multiple lua processes.

+ Support inverting client-server. At present, the vscode plug-in acts as the server, and the lua process acts as the client. Support setting inversion, which is convenient for real machine debugging.

+ Support require path contains . , currently only require("A/B") is supported, and the subsequent support is the form of require("A.B"), no need to set

+ Support files of the same name in autoPath mode

+ Retest and optimise the real machine debugging, and fix the possible problems of the real machine debugging socket connection

+ [More updated records](. /CHANGELOG.md)

# Dependence and applicability

The debugger function depends on luasocket and can run in slua, slua-unreal, xlua and other development environments that have integrated luasocket. When running in other environments (such as console), users need to guarantee l Uasocket is available.

Other dependent items (inclued in the plug-in, no need for manual installation by the user):
