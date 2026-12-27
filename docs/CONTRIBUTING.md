# Contributing to Crafting Dead

[Project overview](./README.md) · [简体中文](./README_zh_cn.md) · [Issues](https://github.com/nexusnode/crafting-dead/issues) · [Discussions](https://github.com/nexusnode/crafting-dead/discussions)

Pull requests are welcome. For a large change, describe the problem and your proposed approach in Discussions so other contributors can weigh in.

## Build the public branch

Install **JDK 17** and run `java -version` to check which JDK your shell uses. The [version settings](../gradle.properties) target Minecraft 1.18.2 and Forge 40.3.0.

```sh
git clone --branch 1.18.x https://github.com/nexusnode/crafting-dead.git
cd crafting-dead
```

From the repository root, use the included Gradle wrapper. On Windows, replace `./gradlew` with `.\gradlew.bat`. The [build workflow](../.github/workflows/crafting-dead.yml) runs the following tasks.

```sh
./gradlew crafting-dead-core:build
./gradlew crafting-dead-survival:build
./gradlew crafting-dead-decoration:build
./gradlew crafting-dead-worldguard:jar
```

The first run downloads Gradle and project dependencies. Check each module’s `build/libs/` directory for its output. See the [workflow history](https://github.com/nexusnode/crafting-dead/actions/workflows/crafting-dead.yml) for the latest build results.

## Java conventions

- Follow the [Google Java Style Guide](https://google.github.io/styleguide/javaguide.html).
- Use `@Override` when overriding a method.
- Replace generated parameter names such as `p_77624_1_` with names that describe their purpose.
- Enable compiler warnings and fix them, including raw types, resource leaks, unused imports and unused variables.
- Qualify instance members with `this` to make the receiver explicit.
- Use braces for every `if` statement, even when the body has one line.

```java
if (this.isReady()) {
  this.reload();
}
```

Use uppercase words separated by underscores for constant fields, for example `MIN_VALUE`, `MAX_BUFFER_SIZE` and `OPTIONS_FILE_NAME`. Use lower camel case for other fields, such as `logger` and `clientConfig`.

The project treats these fields as constants.

- All `static final` primitives, including implicit constants in interfaces.
- `static final` object references never followed by a dot in use.
- `static final` arrays never indexed with `[` in use.

## Send a pull request

Target `1.18.x` and keep the change focused. Explain what a player or server operator will notice, link related issues and describe the checks you ran. For a gameplay change, include steps another person can follow in Minecraft. If a build fails, include the failing task and the relevant error with any private data removed.

Please read the [project license](../LICENSE.txt) before using or distributing project files.
