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

## Network and credentials

The plugin has no server of its own and sends no usage data. It connects only to these servers, to look for versions:

| Server | When |
|---|---|
| The repositories in your POM files | Always, except repositories with releases turned off |
| Maven Central (`repo.maven.apache.org`) | Always, unless a mirror in `settings.xml` replaces it or your POM has its own repository with the id `central` |
| The mirrors and proxies in `settings.xml` | When they match a repository |
| Sonatype search (`central.sonatype.com`) or your own **Search URL** | Only if you change **Update strategy** to `Http`. The servers above are then not used for versions |

- **What the servers see:** the group ID, artifact ID and versions of your dependencies and plugins, as in a Maven build. Without a mirror, Maven Central also gets the names of your company artifacts. To prevent this, add a mirror for `central` or `*` to `settings.xml`.
- **Repository logins:** the plugin sends the login of a `<server>` only to the repository or mirror with the same `id`, and only over `https://`. The one exception is a mirror URL that you wrote in `settings.xml` yourself: it can also use `http://`.
- **Proxy logins:** they go only to that proxy.
- **Passwords:** the plugin reads them from `settings.xml` and does not save them. It can decrypt `{...}` passwords with `settings-security.xml`.
- **Projects that you do not trust:** the plugin does not look for versions in them.

To stop the version checks in the background, turn off **Prefetch versions in the background** in **Settings | Tools | Maven Plug-in Extensions**. The check in an open `pom.xml` is the *Update dependency version* inspection, which you can turn off in **Settings | Editor | Inspections**. Without a license, also turn off **Show update count**.

## License

[End-user license agreement](MavenPluginExtensionLicense)
