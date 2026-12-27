# Maven Plug-in Extensions: support

Help, bug reports and feature ideas for [Maven Plug-in Extensions](https://plugins.jetbrains.com/plugin/26139-maven-plug-in-extensions), a plugin for IntelliJ IDEA. The source code is not public.

The plugin finds outdated Maven dependencies, suggests newer versions from Maven Central or your company repository, and resolves the properties that Maven plugins create.

[![Watch the 46-second demo](https://i.ytimg.com/vi/uXwlVbE129Y/hqdefault.jpg)](https://youtu.be/uXwlVbE129Y)

## Get help

- [Report a bug](https://github.com/Lekanich/maven-plugin-extensions-support/issues/new?template=bug.yml)
- [Suggest a feature](https://github.com/Lekanich/maven-plugin-extensions-support/issues/new?template=feature.yml)
- For a private question, use the contact details on the [Marketplace page](https://plugins.jetbrains.com/plugin/26139-maven-plug-in-extensions).

> [!WARNING]
> Issues are public. Remove passwords, tokens, `settings.xml` logins and internal company addresses before you post.

## Get started

1. In IntelliJ IDEA, open **Settings | Plugins | Marketplace** and install **Maven Plug-in Extensions**.
2. Open a Maven project. The plugin works without configuration.
3. In `pom.xml`, put the caret on a marked version and press **Alt+Enter** (**⌥⏎** on macOS).

| To do this | Do this | License |
|---|---|:---:|
| Update one version | **Alt+Enter**, then **Update to …** | Paid |
| Update many versions | **Alt+Enter**, then **Update all minor versions** or **Update all patch versions** | Paid |
| Move versions to properties | **Alt+Enter**, then **Extract …** | Paid |
| Complete a property of a Maven plugin in `pom.xml` | Type `${`, then press **Ctrl+Space** | Free |
| Do the same in `*.properties` and other filtered text files | Type `${`, then press **Ctrl+Space** | Paid |

Properties of `properties-maven-plugin`, `build-helper-maven-plugin` and `buildnumber-maven-plugin` (from version 2025.1.10) are free. Properties of `git-commit-id-maven-plugin` need a license. Paid features have a 30-day free trial.

## Use a company repository

The plugin reads the repositories in your POM files, and the mirrors, proxies and logins in `~/.m2/settings.xml`. To use a different file, set **Maven settings file** in **Settings | Tools | Maven Plug-in Extensions**.

If a new version does not show, click **Clear Cache** on the same page. The plugin keeps the version lists for 24 hours by default.

## License

[End-user license agreement](MavenPluginExtensionLicense)
