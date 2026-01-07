USE_ADHOC_TOOL = False

if USE_ADHOC_TOOL:
    system_binary(
        name="zsh",
        binary_name="zsh",
    )

    adhoc_tool(
        name="gofmt",
        runnable=":zsh",
        args=[
            "-c",
            'source {chroot}/go.env && "$GOROOT/bin/gofmt" -l -w "$@"',
        ],
        workdir="/",
        execution_dependencies=[
            "//:find_goroot",
        ],
    )

else:

   shell_command(
        name="gofmt",
        command= 'source {chroot}/go.env && "$GOROOT/bin/gofmt" -l -w "$@"',
        workdir="/",
        execution_dependencies=[
            "//:find_goroot",
        ],
    )

code_quality_tool(
    name="gofmt_tool",
    runnable=":gofmt",
    file_glob_include=["**/*.go"],
    args=[],
)
