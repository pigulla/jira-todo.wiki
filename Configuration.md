# Configuration

The command line interface uses [yargs](http://yargs.js.org/) for configuration so it can be configured through various methods including config files, your `package.json` and environment variables. Please refer to their [documentation](http://yargs.js.org/docs/) for more details.

### Quickstart

To quickest way to get your basic configuration set up is to use the `jt-configure` command. It will ask a series of questions and print your JSON config at the end which you can then copy-and-paste to a config file:

[[images/interactive-configure.png]]

And to make your life even easier, it contacts the Jira server and retrieves the list of projects, issue types and issue status so you can interactively select those you want (and don't have to worry about finding out all those numeric ids by hand).

## Your Jira password
The command line supports setting your Jira password via the [`--jiraPassword`](#--jiraPassword) option. However, this is not advisable because your password is visible to anyone who can access your command line history (or look over your shoulder). Storing the password in a configuration file is slightly better but still generally a bad idea. Instead, it is recommended that you provide the password via a environment variable (`JT_JIRA_PASSWORD`).

At this point, jira-todo does not yet support authentication via OAuth. If you absolutely require this, please open an [issue](https://github.com/pigulla/jira-todo/issues) and I will consider adding it in one of the next releases.

---

## Options

### General Configuration
#### --directory _\<string\>_
The path to the base directory. Both [--pattern](#--pattern) and [--ignore](#--ignore) are resolved relative to this. Defaults to the current working directory.

#### --pattern _\<string\>_
A [glob](https://www.npmjs.com/package/glob) pattern that specifies which files to process. The default is `**/*.js`, meaning all files ending with `.js` in the directory given in [--directory](#--directory) or any of its subdirectories.

#### --ignore _\<string\>_
A [glob](https://www.npmjs.com/package/glob) pattern that specifies which files _not_ to process. Can be given multiple times.

#### --dot
By default, files and directories starting with a dot are ignored. If this option is set, dots are treated as regular characters.

#### --withModules
If set, the string `**/node_modules/**/*` is not automatically added to the list of ignored patterns.

#### --keyword _\<string\>_
Define a keyword that will be treated as a 'todo' (case insensitive). Defaults to `todo` and `fixme`. Can be specified multiple times. Keep in mind that specifying this option resets the default, so `jt --keyword bugfix` will no longer trigger on `todo` or `fixme`.

#### --config _\<string\>_
Path to a JSON config file to use.

#### --warnOnly
If set, terminate with exit code zero even if problems were found (unless an error occurs).

---

### Parser Configuration

The parser options are passed through to [Espree](https://github.com/eslint/espree), please check out their documentation for more details.

#### --sourceType _\<string\>_
The type of script to be parsed, either `module` or `script`.

#### --ecmaVersion _\<number\>_
The ECMAScript version you are using. Valid options are `3`, `5`, `6` and `7`.

#### --jsx
Enable JSX support.

#### --globalReturn
Enable return in global scope.

#### --impliedStrict
Enable implied strict mode.

#### --experimentalObjectRestSpread
Allow experimental object rest/spread.

---

### Logging and Output
By default, `jira-todo` writes its result in JSON format to stdout and logs to stderr. This can be configured with the following options.

#### --output _\<string\>_
Specify the output file to write to. If this option is not set, the output will be written to stdout.

#### --format _\<string\>_
The desired format of the output. Available options are `checkstyle`, `json` and `text` (a human-readable format). Defaults to `text`.

#### --logFormat _\<string\>_
The desired format of the log output. Internally, [`bunyan-format`](https://www.npmjs.com/package/bunyan-format) is used, so the available options are `short`, `long`, `simple`, `json` and `bunyan`. Additionally, `null` can be used to disable logging altogether. Defaults to `null`.

#### --incudeValid
Include todos referencing valid issues in the output. Particularly useful when using the Checkstyle formatter which will generate errors for invalid issues and info-level messages for valid ones.

#### --verbose
Increase the verbosity of the log output (useful for debugging). Can be specified multiple times.

#### --monochrome
Disable color for all messages written to stdout.

---

### Jira settings

#### --jiraHost _\<string\>_
The hostname of the Jira server (without the leading `http://`) or a path.

#### --jiraProtocol _\<string\>_
The protocol to use when connecting to the Jira server. Allowed values are `http` and `https`. Defaults to `https`.

#### --jiraPort _\<string\>_
The port of the Jira server. Defaults to 80 (if `--jiraProtocol` is `http`) or 443 (if it is `https`).

#### --jiraUsername _\<string\>_
The username of the Jira account to connect to using basic authentication. Do not specify this option if you want to connect anonymously.

#### --jiraPassword _\<string\>_
The password of the Jira account to connect to using basic authentication. Do not specify this option if you want to connect anonymously.

---

### Issue Handling
By default, no projects are allowed and all issue types and statuses are valid. This can (and should) be tweaked with the following options.

#### --projectsDefault _\<string\>_
The default setting for projects that are not explicitly listed in [`--projectsFilter`](#--projectsFilter). If set to `excluded`, `--projectsFilter` is interpreted as a whitelist. If set to `included`, `--projectsFilter` is interpreted as a blacklist.

#### --projectsFilter _\<string\>_
Project keys to explicitly allow or forbid depending on the default behaviour defined via [`--projectsDefault`](#--projectsDefault). Can be specified multiple times.

#### --issueTypesDefault _\<string\>_
The default setting for issue types that are not explicitly listed in [`--issueTypesFilter`](#--issueTypesFilter). If set to `excluded`, `--issueTypesFilter` is interpreted as a whitelist. If set to `included`, `--issueTypesFilter` is interpreted as a blacklist.

#### --issueTypesFilter _\<string\>_
Issue type id to explicitly allow or forbid depending on the default behaviour defined via [`--issueTypesDefault`](#--issueTypesDefault). Can be specified multiple times.

#### --issueStatusDefault _\<string\>_
The default setting for issue status that are not explicitly listed in [`--issueStatusFilter`](#--issueStatusFilter). If set to `excluded`, `--issueStatusFilter` is interpreted as a whitelist. If set to `included`, `--issueStatusFilter` is interpreted as a blacklist.

#### --issueStatusFilter _\<string\>_
Issue status id to explicitly allow or forbid depending on the default behaviour defined via [`--issueStatusDefault`](#--issueStatusDefault). Can be specified multiple times.

#### --allowTodosWithoutIssues
If set, todos (i.e. strings that match the given [keywords](#--keywords)) do not require an associated Jira issue.

---

### Other Options
#### --help
Display a help message and exit.

#### --version
Display the version string and exit.
