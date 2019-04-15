# Checkstyle
1. To enable `Idea` to use `checkstyle` as a format of a code-style scheme you can install the `CheckStyle-IDEA` plugin. To install it you need to search for it on the installation window - `File` -> `Settings` -> `Plugins`.

2. After installation, you will be able to set our project `checkstyle` profile. Go to the `File` -> `Settings` -> `Other Settings` -> `Checkstyle` and change the next properties:

- `Checkstyle version` = `7.6.1`
- `Scan Scope` = `All files in project`
- `Treat Checkstyle errors as warnings` = `true`

3. Then add (`+`) our project `checkstyle` profile (`config/checkstyle/checkstyle.xml`) in the `Configuration File`. And make this profile the only `active` one.

4. Finally, import our configuration as `Idea` code style profile under `File` -> `Settings` -> `Editor` -> `Code Style`. It is a value of `Scheme` property, under gear icon - `⚙` -> `Import scheme` -> `Checkstyle Configuration`.

Ta-da, `Idea` uses rules that we all agreed on!=D