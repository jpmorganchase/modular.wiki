```json
{
  "configurations": [
    {
      "name": "Debug Tests",
      "type": "node",
      "request": "launch",
      "program": "${workspaceRoot}/node_modules/modular-scripts/dist-cjs/cli.js",
      "args": [
        "test",
        "--watchAll=false",
        "--runInBand"
      ],
      "cwd": "${workspaceRoot}",
      "console": "integratedTerminal",
      "disableOptimisticBPs": true
    }
  ]
}
```