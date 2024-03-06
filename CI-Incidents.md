# Everything that went wrong with CI and related

## 06 March 2024

Module system on central is broken. Modules are not correctly loaded, jobs crash.

#### Example error message
```
We are on a RedHat 9 node
Loading climacommon/2024_02_27
  ERROR: Unable to locate a modulefile for 'nsight-systems/2023.3.1'
  ERROR: Load of requirement nsight-systems/2023.3.1 failed
```

#### Due to
External factors