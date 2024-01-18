This page will cover the issue as described and fixed on [this FIRST page](https://docs.wpilib.org/en/stable/docs/yearly-overview/known-issues.html#visual-studio-code-reports-unresolved-dependency) and focuses on the 'Unresolved Dependency' error that Nick and myself were dealing with. If you have this error, or a similar error, this should fix it.

Issue: Java programs will report Unresolved dependency: org.junit.platform junit-platform-launcherJava(0) on build.gradle. Programs that use unit tests will fail to build.

To fix it, do the following:

On Windows execute the following in powershell:

`Invoke-WebRequest -Uri https://repo.maven.apache.org/maven2/org/junit/jupiter/junit-jupiter/5.10.1/junit-jupiter-5.10.1.module -OutFile C:\Users\Public\wpilib\2024\maven\org\junit\jupiter\junit-jupiter\5.10.1\junit-jupiter-5.10.1.module`
`Invoke-WebRequest -Uri https://repo.maven.apache.org/maven2/org/junit/junit-bom/5.10.1/junit-bom-5.10.1.module -OutFile C:\Users\Public\wpilib\2024\maven\org\junit\junit-bom\5.10.1\junit-bom-5.10.1.module`

On Linux/macOS execute the following in your terminal:

`curl https://repo.maven.apache.org/maven2/org/junit/jupiter/junit-jupiter/5.10.1/junit-jupiter-5.10.1.module -o ~/wpilib/2024/maven/org/junit/jupiter/junit-jupiter/5.10.1/junit-jupiter-5.10.1.module`
`curl https://repo.maven.apache.org/maven2/org/junit/junit-bom/5.10.1/junit-bom-5.10.1.module -o ~/wpilib/2024/maven/org/junit/junit-bom/5.10.1/junit-bom-5.10.1.module`

After running those, you’ll need to refresh Java intellisense in VS Code for it to pick up the new files. You can do so by running the
 
`Clean Java Language Server Workspace` 

command in VS Code. To do this, you need to open the command palette. You can open the command palette by using ctrl + ` 