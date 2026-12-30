---
title: Scripting Suite Execution
nav_order: 9
parent: Advanced Features
layout: docs
section: docs
---
# Scripting Suite Execution

## Overview

NOTE: This feature is experimental and details are subject to change.
These changes may break scripts until this feature is officially released.

NOTE: Inferno Core 1.8.0 changed the format of expected results files and what is compared:
- Existing expected results files will not match with the default settings until they are regenerated. Run
  `bundle exec inferno execute_script -u` for each script and review the changes with
  `git diff` before committing (see [Updating Expected Results](#updating-expected-results)).
- Existing expected results files can still be compared as before while confirming a change
  (see [Comparing Against Expected Results Files in the Prior Format](#comparing-against-expected-results-files-in-the-prior-format)).
- Requests and inputs/outputs are now compared by default, which may require scripts to add
  [normalizations](#normalized-strings) for details that vary between runs, such as UUIDs or tokens,
  or to [disable these comparisons](#disabling-comparisons).
- Script configuration files are now validated before they run, so existing scripts with errors
  may fail until the reported issues are addressed.
- `alternate_expected_files` conditions on the `inferno_base_url` field now check the configured
  base URL when `-I` isn't provided, rather than an empty string. Scripts that selected an alternate
  file by matching an empty value (e.g., `not_matches: '.+'`) should match the local base URL instead
  (see [Expected Result File Identification](#expected-result-file-identification)).
- Results that differ only in warning or info messages now pass by default, though the
  differences are still reported (see [Warning and Info Message Differences](#warning-and-info-message-differences)).
- The [`http_get` step action](#what-action-to-take) requires Inferno Core 1.7.0 or later.

Inferno supports the scripting of test suite execution through the `inferno execute_script`
[CLI command](/docs/getting-started/inferno-cli#complex-scripted-execution). This command takes
as input the location of one or more [configuration files](#creating-script-configuration-files)
that tell Inferno when and how to perform
execution steps both inside and outside of Inferno. The results of the session are compared
against the results of a known-good execution to identify any regressions. The script
can be executed against the local Inferno instance or a specific remote instance. These scripts
can be built into [CI/CD Pipelines](/docs/ci-cd-usage#using-the-inferno-execute_script-cli-for-complex-orchestration).

## Execution

Two standard options for executing scripts include:
- Executing one or more scripts using the `execute_script` CLI: See the [CLI documentation](/docs/getting-started/inferno-cli#complex-scripted-execution)
  for details on the command.
- Executing all scripts defined in the test kit's `execution_scripts` directory within GitHub,
  either in response to a commit or a manual trigger. See 
  [CI / CD Usage](/docs/ci-cd-usage#using-the-inferno-execute_script-cli-for-complex-orchestration)
  for additional details.

### Execution Process and Output

When a script is executed, the following phases are performed:
1. Sessions are created
2. Steps are executed
3. Results are checked

During execution, Inferno will print to the terminal details on its polling, matching, and actions during
execution and provide a summary of the results comparison performed.

Before creating any sessions, Inferno validates the script configuration file and exits
with exit code 1 if problems are found, such as a missing or invalid key, a step without
exactly one action, an invalid or [self-matching](#normalized-strings) normalization rule, an
expected results file that can't be read or isn't a JSON array of results, or `command` steps without the
`--allow-commands` option.

Inferno will use exit code 3 when an error is encountered during execution. Error cases include the following,
separated into cases where a detailed results comparison is performed and those
where it is not:
- Results comparison performed
  - Compared results for one or more sessions did not match, other than
    [tolerated warning or info message differences](#warning-and-info-message-differences).
  - Script execution reached an unmatched stable state (no step specified for a `done`, `created`,
    or `waiting` state).
  - Script execution detected a loop (the same step matched twice in a row).
  - A `command` exited with a non-zero status or an `http_get` request could not be made.
- No results comparison performed
  - The expected results file for one or more sessions did not exist and was generated.
  - Script execution had to be interrupted due to a timeout. 
  - The results contained an `error` result, indicating a problem in the test logic.
  - A template token could not be resolved or a file input could not be found.

Otherwise, the CLI command will end with exit code 0 indicating success.

#### Session Creation

Test suite sessions for the execution are detailed in the [`sessions`](#sessions) section of the script
configuration file. Creation is performed using the
[`inferno session create` CLI](/docs/getting-started/inferno-cli#manage-sessions).

#### Step Execution

The steps taken during execution are detailed in the [`steps`](#steps) section of the script
configuration file.

Inferno checks the status of sessions for next step polling using the [`inferno session status` CLI](/docs/getting-started/inferno-cli#manage-sessions). It may also use the [`inferno session cancel` CLI](/docs/getting-started/inferno-cli#manage-sessions) if it needs to cancel a session.

To start runs, Inferno uses the [`inferno session start_run` CLI](/docs/getting-started/inferno-cli#manage-sessions).

#### Check Results

For each session in the script, Inferno will compare the results in the expected results
file (see [Expected Result File Identification](#expected-result-file-identification))
to the results of the completed session execution. Configuration of the comparison is
detailed in the [`comparison_config`](#result-comparison-config) section of the script
configuration file.

There is no requirement that the tests must pass for the results check to succeed.
The expected results file can indicate that some or all entries have a failing result
(e.g., `fail` or `skip`) with particular details in their `result_message` and `messages`
fields. This allows scripts that verify that particular tests fail under certain conditions
and indicate this with expected messages. However, if any tests end with an `error` result,
indicating a problem in the test execution logic, the script execution will fail and result
comparison will be skipped.

Comparison is performed by the `execute_script` CLI using the same comparison logic as the
[`inferno session compare` CLI](/docs/getting-started/inferno-cli#manage-sessions), but with
knowledge of the script's sessions and configured normalizations. Comparison involves the following steps:
- normalize the actual and expected results using the session id, standard, and configured
  [normalizations](#normalized-strings). Expected results files are stored already normalized,
  so this normally changes only the actual results.
- match individual result entries using the runnable id (`test_id`, `test_group_id`, or `test_suite_id`).
- compare the matched result entries, looking at (each except the status can be disabled in
  the [`comparison_config`](#disabling-comparisons) section of the script configuration
  file or using command flags.)
  - the status (e.g., pass, fail),
  - the result message (disable via CLI with `--no-compare-result-message`),
  - individual messages, including type and message text (disable via CLI with `--no-compare-messages`),
  - requests, including direction, verb, URL, and status (disable via CLI with `--no-compare-requests`),
  - inputs and outputs, including name and value (disable via CLI with `--no-compare-io`).

A comparison is performed only when neither the command line nor the script configuration
file turns it off.

Messages, requests, and inputs and outputs are each compared as unordered lists: entries are
matched by their compared fields regardless of the order in which they appear, and a duplicate
entry must appear the same number of times on both sides. Input and output values too large for
Inferno to display are replaced in results with a message containing a link that varies by run,
so for these only the fact that the value was too large is compared. A result entry that appears
in only one of the expected and actual results doesn't match.

#### Warning and Info Message Differences

Warning and info messages, such as validation messages that depend on services like
`tx.fhir.org`, can change between runs without the results changing. So by default, when
messages are compared, a result whose only differences are in warning or info messages
passes. These differences are still reported: Inferno logs that the comparison passed despite
the number of warning or info message differences, and the actual results and comparison
analysis files are still written so they can be reviewed.

A result still fails when
- an error message (or a message of any type other than warning or info) differs,
- a message's type changed (e.g., from `warning` to `error`), since that leaves an unmatched
  error message on one side,
- any other compared field (the status, result message, requests, or inputs and outputs) also differs, or
- the result exists in only one of the actual and expected results.

To fail on warning and info message differences as well, for example when testing an update
to the validator or a terminology server, either
- set `strict_messages: true` in the script's [`comparison_config`](#disabling-comparisons)
  (or for a single session in a multi-session script), or
- run with the `--strict-messages` command line flag, which applies to every script and session
  in the run, regardless of the script's settings.

Note that the standalone `inferno session compare -f` CLI applies the standard normalizations
for the Inferno given with `-I`, but it doesn't know the script's sessions or its
`normalized_strings`. Expected results files that contain `<NAME.session_id>` placeholders
or depend on the script's normalizations must be compared by running the script.

When the actual and expected results do not match, including when they pass with only
[tolerated warning or info message differences](#warning-and-info-message-differences),
two files will be written in the same location as the expected file:
- actual results: a json file with the actual results in the same form as the expected
  results file (only the compared fields, normalized).
- comparison analysis: a csv file with details of results that differed, including normalized details.

These files are named using the same prefix as the expected results file (the part of the file
name before `expected.json`), include a timestamp for the execution so that they will be unique
for each script execution, and, when the `-I` option is used, end with a suffix identifying the
Inferno host (e.g., `g10_actual_results_20261202_120000_inferno.healthit.gov.json`).

#### Expected Results Files

Expected results files contain only the fields used in comparison: the result's test, group,
or suite id, `result`, `result_message`, `messages` (type and message), `requests` (direction,
verb, URL, and status), and `inputs`/`outputs` (name and value). Fields for comparisons
[turned off in the script configuration file](#disabling-comparisons) are not stored, though
the command line `--no-compare-*` flags don't change what is stored. Values are stored with
all [normalizations](#normalized-strings) applied, results are listed in the order the suite
defines them, as in the UI (each group before its contents), and the entries in each list are
sorted, so regenerating an expected results file only changes it when compared content
changes. To get a session's full results (including result and request ids and timestamps),
use the [`inferno session results` CLI](/docs/getting-started/inferno-cli#manage-sessions).

When the target expected results file does not exist, it will be written using the results
of the run. The `execute_script` CLI will exit with an error status when the file
is created, unless the `-u` flag is used. After creation of an expected results
file in this way, users should review the results using the file and/or the Inferno
UI to make sure that they are the expected results as subsequent script executions
will perform the comparison using that file as the expected results.

#### Updating Expected Results

When a change intentionally alters results, run the affected scripts with
`--update-expected` (`-u`):

```sh
bundle exec inferno execute_script -u execution_scripts/path/to/script.yaml
```

Expected results files are overwritten with the actual results whenever their stored content
would change (not only when results don't match), instead of writing actual results and
comparison files, and the comparison is treated as passing. Files that are already current
aren't rewritten. Review the changes with `git diff` before committing.

Because expected results are stored already normalized, regenerate the affected expected
results with `-u` and review the diff after
- adding, changing, or removing a [normalization rule](#normalized-strings),
- changing `normalize_session_ids` or `default_normalizations`,
- renaming a session, or
- changing a [comparison setting](#disabling-comparisons) in the script configuration file.

#### Comparing Against Expected Results Files in the Prior Format

Expected results files written before Inferno Core 1.8.0 contain the session's full results
without normalization. Regenerating them with `-u` is the long-term fix, but the resulting diff
mixes the format change with any change in results, so on its own it can't confirm that a change
didn't alter results. To first check results against the existing files, add the following to
the script's `comparison_config`, which compares as earlier versions did:

```yaml
comparison_config:
  normalize_session_ids: false
  default_normalizations: false
  compare_requests: false
  compare_io: false
```

With these settings:
- Only the status, result message, and messages are compared. Only the script's
  `normalized_strings` are applied, to both the existing file and the actual results.
- Fields in the existing file that aren't compared, such as ids, timestamps, and requests,
  are ignored.
- When results don't match, Inferno warns that the expected results appear to be in an older
  format. The actual results file written alongside uses the new format, so use the comparison
  CSV file rather than diffing the two JSON files.

Don't use `-u` while these settings are in place: it would write a new-format file without
requests or inputs/outputs and with raw session ids, which won't match the next run.

To migrate a script:
1. Add the settings above and run the script to confirm its results still match.
2. Remove the settings, keeping any comparison you want to stay disabled (e.g., `compare_io: false`).
3. Run the script with `-u` and review the diff. Expect the whole file to change.
4. Run the script again without `-u` to confirm it matches. If requests or inputs/outputs
   differ between runs, add [normalizations](#normalized-strings) or
   [disable those comparisons](#disabling-comparisons), then repeat steps 3 and 4.

#### Cleaning Up Result Files

The actual results and comparison analysis files written when results don't match include a
timestamp, so they accumulate across runs. Test kits created from the
[inferno-template repository](https://github.com/inferno-framework/inferno-template) or the
[`inferno new` CLI command](/docs/getting-started/inferno-cli.html#creating-a-new-test-kit)
ignore these files in git (`execution_scripts/**/*_actual_results*.json` and
`execution_scripts/**/*_compared_results*.csv` in `.gitignore`), so once they are no longer
needed they can be removed with `git clean`:

```sh
# List the files that would be removed
git clean -nX execution_scripts

# Remove them
git clean -fX execution_scripts
```

Note that `-X` removes all git-ignored files under `execution_scripts`, not only result files,
so check the dry run output first if you keep other ignored files there.

## Creating Script Configuration Files

At a high-level, the script configuration file contains instructions for
- The session(s) to create, including any suite options and presets to use
- The steps to take to execute the script, each including an action, when to perform it,
  and which session will act next if there are multiple Inferno sessions involved.
- Normalizations of the results to make sure that executions are comparable across runs
  and Inferno instances.

The easiest way to think about creating a script configuration file is that it mirrors
the manual steps taken in the UI to execute an Inferno test session of a particular suite
against a specific system. Go through the manual execution steps and note each time there
is an interaction with the Inferno UI or a state in Inferno that triggers an interaction
with the tested system: each of these will become a step within the script.

The rest of this section provides details on how to turn the manual execution into a script file.
See the documentation at the top of the [`execute_script.rb`](https://github.com/inferno-framework/inferno-core/blob/main/lib/inferno/apps/cli/execute_script.rb)
file for a complete format reference.

### Sessions

Each script configuration file will indicate a list (sequence) of one or more Inferno sessions to create under
the `sessions:` top-level key. Each entry includes
- **Suite** (`suite:`): *Required* - the internal id for the suite or the title (or short title)
  selected in the UI.
- **Name** (`name:`): *Conditional* - a short key used to refer to the session in steps, template
  tokens (e.g., `{<name>.session_id}`), and the per-session `comparison_config:` entries.
  Required when multiple sessions are defined, otherwise optional (the suite id is used as the
  key when no name is given). Names must be unique and must not contain whitespace, `.`, `{`, or `}`.
- **Preset** (`preset:`): *Optional* - the internal id or title of a preset to use for the session.
- **Suite Options** (`suite_options:`): *Optional* - pairs of `key: value` entries each
  corresponding to a suite option. The key can be either the internal id or the title from the UI.
  The value can be either the internal value or the label from the UI.

### Result Comparison Config

After completing the script, the results of the executed session will be compared for each
session to the expected results recorded in the session's expected results file. This
comparison includes for each test:
- the status (e.g., pass, fail)
- the result message
- individual messages
- requests
- inputs and outputs

Each [expected results file](#expected-results-files) contains the compared fields of the
session's results in normalized form.
These files are too complex to create by hand, so Inferno generates the target file
the first time a script is run and whenever the `--update-expected` (`-u`) flag is
used. Developers are expected to review the results of the Inferno session to
confirm that the results represent the desired outcome as further runs will be compared
against what has been recorded.

Because direct comparison of results from different runs across different systems (e.g., local vs
deployed) will not always be directly comparable, three mechanisms are provided to tweak
the actual and/or expected results to facilitate like-to-like comparison.

All configurations around results comparison are nested under the `comparison_config:` top-level
key.

#### Normalized Strings

Before comparing the actual results to the expected results, Inferno will replace 
a standard set of strings as well as those indicated in the `normalized_strings:` key.
This prevents these values, which are expected to be different between runs and across
different Inferno hosts, from triggering an execution failure. Each entry in the sequence can be
- A raw string: the exact string and its URL-encoded form are replaced with the string `<NORMALIZED>`
- A raw regex (a string wrapped in `/.../`, optionally followed by flags such as `i`):
  strings matching the regex are replaced with the string `<NORMALIZED>`. Unlike raw strings,
  URL-encoded forms are not automatically replaced.
- An object with two keys that provides specific replacement strings (useful for debugging):
  - `patterns:` a sequence of strings or regexes used to identify the strings to replace,
    which behave like the raw forms. (for single-entry lists, the `pattern:` can be used
    instead with the single value)
  - `replacement:` the string that replaces the patterns (e.g., `<UUID>`)

Because expected results are stored already normalized and are normalized again when compared,
a rule's pattern must not match its own replacement. For example, a pattern of `token` with
replacement `<token>`, or `/[A-Z]{4,}/` with the default `<NORMALIZED>`, would change the stored
text again on every comparison so that it never matches. Rules whose pattern matches their own
replacement are reported as errors before the script runs. This check looks at each rule's
replacement on its own, so rules can still interact in ways it doesn't catch, such as one rule's
replacement matching another rule's pattern (including the standard normalizations below) or
a pattern that matches its replacement only in context (e.g., `/(?<=code=)\w*/`, which also
matches the empty text after `code=` in `code=<NORMALIZED>`). If a script's results don't match
right after regenerating them with `-u`, check the comparison output for a value that was
normalized again.

By default, session ids for every session in the script are replaced with `<NAME.session_id>`
(where `NAME` is the session name, or the suite when no name is given) before the
configured normalizations are applied, so configured rules can refer to these placeholders.
Include `normalize_session_ids: false` in the comparison config to disable this.

The configured normalizations also do not need to include these standard normalizations which
are performed automatically unless disabled by including `default_normalizations: false`
in the comparison config:
- Applied before the configured normalizations (note that these placeholders can be used in the
  script-specific normalization rules):
  - ISO 8601 timestamps are replaced with `<TIMESTAMP>`.
- Applied after the configured normalizations:
  - The Inferno base URL (with or without its scheme's default port, e.g., `:443`)
    is replaced with `<INFERNO_BASE_URL>`
  - Any remaining 64-character lowercase hex values (e.g., wait identifiers created
    with `SecureRandom.hex(32)`) are replaced with `<RANDOM_64_CHAR_HEX>`. This runs
    last so that a script's own rules for these values take precedence.

Because the base URL is replaced after the configured normalizations, write rules for values
within Inferno URLs without the base URL. For example, a rule with pattern
`/resume\?token=\w+/` and replacement `resume?token=<TOKEN>` stores
`<INFERNO_BASE_URL>/custom/demo/resume?token=<TOKEN>` whichever Inferno the script runs
against. Rules can also match URLs that happen to start with the base URL of one Inferno,
such as canonical URLs under `https://inferno.healthit.gov/suites`, so that they're
normalized the same way when run against any Inferno. Keep such rules specific to those URLs
(e.g., include the canonical's path): a rule for `https://inferno.healthit.gov/suites` alone
also matches that Inferno's own URLs when run against it, so they would be stored differently
than when run elsewhere.

The base URL is replaced only where it's a URL to the same Inferno: where it's followed by
`/`, `?`, `#`, or the end of the URL (whitespace, a quote or bracket, or punctuation such as
a sentence-ending `.` or `:`). This includes its URL-encoded form, e.g., in a `redirect_uri`
value. It isn't replaced within a different host, port, or path: with a base URL of
`http://localhost:4567`, `http://localhost:45678` and `http://localhost:4567.example.com`
are left as is, as is `.../suites.json` when the base URL ends in `/suites`. It also isn't
replaced in a different case (`HTTP://LOCALHOST:4567`), with JSON-escaped slashes
(`http:\/\/localhost:4567`), without its scheme (`localhost:4567`), or when URL-encoded
twice. Add rules for these to the script's `normalized_strings` if its results need them.

For example, the following configuration normalizes the reference server
url, pkce code challenges, and UUIDs, each with a specific replacement string
for ease of debugging.

```yaml
comparison_config:
  normalized_strings:
    - replacement: <REFERENCE_SERVER_URL>
      patterns:
        - https://inferno.healthit.gov/reference-server # prod reference server
        - https://inferno-qa.healthit.gov/reference-server # qa reference server
    - replacement: code_challenge=<CODE_CHALLENGE>
      pattern: /code_challenge=[A-Za-z0-9_-]{43}/
    - replacement: <UUID>
      pattern: /\b[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}\b/i
```

Only values that change on every run and are unlikely to be mistaken for anything
else are normalized by default. Other values often change between runs too, but
whether they do depends on the test kit, and normalizing a value that doesn't vary
hides real differences (e.g., a test returning the wrong resource id). Common
normalizations to consider adding when a script's results need them include the following:

```yaml
comparison_config:
  normalized_strings:
    # UUIDs. Use only if the script's UUIDs are generated on each run: fixed
    # UUIDs, such as resource ids from fixtures, should usually be compared.
    - replacement: <UUID>
      pattern: /\b[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}\b/i
    # JWTs, which usually contain issued-at and expiration times. The signature
    # segment is empty for unsigned (alg: none) tokens.
    - replacement: '<JWT>'
      pattern: /eyJ[A-Za-z0-9_-]+\.eyJ[A-Za-z0-9_-]+\.[A-Za-z0-9_-]*/
    # PKCE code challenges using the S256 method, which are always 43 characters
    - replacement: code_challenge=<CODE_CHALLENGE>
      pattern: /code_challenge=[A-Za-z0-9_-]{43}/
    # Timestamps in a decoded JWT
    - replacement: <EXP>
      pattern: '/"exp\\*":\s*\K\d{10}(?!\d)/'
    - replacement: <IAT>
      pattern: '/"iat\\*":\s*\K\d{10}(?!\d)/'
```

Prefer rules tied to where a value appears, like the code challenge rule above, over rules
for a value's general shape. A rule for any long base64 string, for example, also
matches attachments and other fixed content.

#### Disabling Comparisons

In some cases, certain parts of the results may be incomparable across runs or it
may be impractical or undesirable to normalize the expected differences away.
Comparison of sections of the results can be disabled using the following
keys under the `comparison_config`:
- the result message: `compare_result_message: false`
- individual messages: `compare_messages: false`
- requests: `compare_requests: false`
- inputs and outputs: `compare_io: false`

When not provided, the default is for the comparison to be performed. When disabled
in this way the associated content is not included in the normalized expected
results file.

In scripts that define multiple sessions, comparisons can be disabled at the
session level by nesting the key under the `sessions` key and then the
configured name of the session, e.g.,

```yaml
comparison_config:
  sessions:
    complex_io:
      compare_io: false
```

A session's setting takes precedence over the script's setting, so a comparison disabled for
the script can also be enabled for a single session (e.g., `compare_requests: true` to compare
requests for only that session). Settings must be `true` or `false`, and unknown or misplaced
settings and session names are reported as errors before the script runs.

Similarly, `strict_messages: true` makes [warning and info message differences](#warning-and-info-message-differences)
fail the comparison. It can be set for the whole script or for a single session, with the
session's setting taking precedence. Unlike the comparison settings above, it doesn't change
what is stored in expected results files. The `--strict-messages` command line flag turns it on
for every session, even when the script sets `strict_messages: false`.

```yaml
comparison_config:
  strict_messages: true
```

#### Expected Result File Identification

By default, the expected results file will be `<yaml basename>_expected.json`. For
example, for a script configuration file named `g10.yaml`, the default expected file
would be `g10_expected.json`. In scripts with multiple sessions, the default for each
session is `<yaml basename>_<session name>_expected.json`. A different file to use as the default can be
specified in the `expected_results_file:` key. Inferno will interpret relative paths
as relative to the script configuration file's directory.

Some suites will have expected differences between session results that go beyond string
normalizations. For example, suites that verify a server's TLS setup will fail
when evaluating a local server without TLS setup, which may be the expected result
when running in a CI/CD environment. For this situation, an alternate expected
results file can be indicated for certain executions. These are indicated under
the `alternate_expected_files:` key which will contain a list (sequence) of entries
each with the following keys:
- **Alternate File** (`file:`): *Required* - the file containing the expected results, relative
  to the script configuration file's directory.
- **Condition** (`when:`): *Required* - a list of conditions which must all match. Each condition
  contains keys for
  - **Target field** (`field:`): *Required* - the value to check. Can be one of
    - `inputs.<name>` to check the value of an input used during the session.
    - `configuration_messages` to check the `messages` field of entries
      in `test_suite.configuration_messages`. `matches:` is satisfied if any message matches, and
      `not_matches:` is satisfied if none do.
    - `inferno_base_url` to check the Inferno host: the value of the `--inferno-base-url` (`-I`)
      option, or the configured base URL when not provided (e.g., `http://localhost:4567` for
      a local Inferno), without a trailing slash.
  - **Match Criteria** (`matches:` and/or `not_matches:`): *Required* - a regex to use to check the value(s)
    either match or don't match. At least one must be provided, and if both are provided, both must
    be satisfied. Values must not be blank. Quote values that YAML would otherwise read as numbers
    (e.g., `'4567'`).

For example, the following configuration tells Inferno to use an alternate expected file
that expects terminology failures when
1. It isn't running on a public Inferno host, and
2. There is a configuration message indicating that there is a terminology build problem.

```yaml
comparison_config:
  expected_results_file: g10_results_expected.json
  alternate_expected_files:
    - file: g10_no_terminology_expected.json
      when:
        - field: inferno_base_url
          not_matches: inferno(-qa)?\.healthit\.gov
        - field: configuration_messages
          matches: ^There is a problem with the terminology resources
```

If there are multiple matching `alternate_expected_files:` entries, the one listed first will be used.

When there are multiple sessions defined, both the `expected_results_file:` and `alternate_expected_files:`
keys must be nested under a `sessions:` object with keys corresponding to the session name. If the
above example was in a multi-session script associated with the session named `g10`, it would
look like this:

```yaml
comparison_config:
  sessions:
    g10:
      expected_results_file: g10_results_expected.json
      alternate_expected_files:
        - file: g10_no_terminology_expected.json
          when:
            - field: inferno_base_url
              not_matches: inferno(-qa)?\.healthit\.gov
            - field: configuration_messages
              matches: ^There is a problem with the terminology resources
```

Note that the `normalized_strings:`, `normalize_session_ids:`, and `default_normalizations:` keys apply to the whole script
and never appear under the `sessions:` key.

### Steps

Each script configuration file will indicate a list (sequence) of steps that are taken by the script under
the `steps:` top-level key. There will be at least 2 in every script:
- an initial `created` state that will be the first step executed.
- a final `END_SCRIPT` action that will be the last step executed.

While steps are executed when they are matched by Inferno's state, only one step is executed at a time
and loops are detected and not allowed. By convention, steps should be listed in the order they will
be executed during script execution.

Each step consists of keys pertaining to the following details
- When to take the step
- What action to take
- How to look for the next step

The following subsections detail the keys related to each of these areas

#### When to take the step

Each step indicates when it will be taken through three keys
- `status:` *Required* - specifies the status to match with options:
  - `done` when a test run has completed
  - `waiting` when a test run is in progress but waiting for external input
  - `created` when a test session has been created, but no runs started yet
- `last_completed:` *Conditional* - specifies a runnable in the form of an
  internal id, short numeric id from the UI, or `suite` for the whole suite.
  - for `done`, will be the test, group, or suite that was executed when the run was started
  - for `waiting`, will be the test that initiated the wait
  - for `created`, will be omitted (nothing executed yet)
- `session:` *Conditional* - the name (not suite id) of the session to match on. When
  omitted, the step can match a state reached in any session. In scripts with multiple
  sessions, it is required when `last_completed` is a short id (since short ids are
  resolved using the session's suite) and recommended otherwise. In scripts with a single
  session, it is omitted.

Additionally, the optional `state_description:` key can be used to provide documentation
describing the state. This has no functional effect, but is echoed during script execution
for debugging purposes.

Note that Inferno can have other statuses (e.g., `queued`, `running`, and `cancelling`), but these
do not represent stable states where Inferno is waiting for an action, so they will never
be used in scripts.

Conversely, Inferno needs to know what to do in any stable state that is reached. If no
step matches a `done` or `created` state that Inferno reaches, then the script will end
with an error (results are still checked). If no step matches a `waiting` state, then Inferno
will cancel the current run (ending the wait) and the script will end with an error once
the cancellation completes (results are still checked).

#### What action to take

There are four kinds of actions that can be taken by a step, each specified by a different
key. Exactly one must be defined for each step:
- `start_run:` Used to execute an Inferno test, group, or suite on one of the sessions
  started by this script. The following sub keys are used.
  - `runnable:` *Required* - the test, group, or suite to execute, specified as a short ID
    from the UI, an internal id, or `suite` for the whole suite.
  - `inputs:` *Optional* - key-value pairs indicating inputs to be merged into those already
    stored in the session (from the preset or previous run inputs or outputs). Each key must
    be the internal name for the input (from the UI, use the yaml or json view of the inputs
    to find the internal name). Values can be
      - *a single value*: used as the literal input value; or
      - *an object or sequence*: the json representation will be used as the input value; or
      - *a file path prefixed with `@`*: the contents of the file will be used as the input value.
        Relative paths are resolved from the directory containing this script file.
  - `session:` *Conditional* - when multiple sessions are defined, the name (not the suite)
    of the session on which the run will be executed; otherwise omitted and the run is
    executed on the single session.
- `http_get:` Specifies an `http` or `https` URL to send a GET request to, such as a URL that
  resumes a waiting test, e.g., `http_get: "{wait_outputs.resume_url}"`. The response body is
  discarded. An error (4xx or 5xx) response is logged but does not fail the script; the
  script fails only if the request cannot be made, such as for an invalid URL, a connection
  failure, or a timeout. The request times out after the step's `timeout` (or the default
  poll timeout when the step does not specify one). Unlike `command:`, `http_get:` steps
  do not require the `--allow-commands` option.
- `command:` Specifies a shell command to execute. For example, an external script that
  automates manipulation of the tested system. For simple requests, such as navigating to an
  attestation URL, prefer `http_get:`, which doesn't require opting in to arbitrary commands.
  See [these considerations](#defining-executing-and-securing-complex-commands)
  for creating, executing, and securing scripts with complex commands. 
- `action:` Script-specific actions to bridge between steps (case-insensitive). Defined actions include:
  - `END_SCRIPT` used on the distinguished final step. The execution will end successfully
    after this step.
  - `NOOP` used on steps that don't require an action, but indicate that another step is
    unblocked. See details in the [discussion of multiple session scripts](#scripts-with-multiple-sessions)
    below.
  - `WAIT` used on transitory `waiting` states that are expected to end without external
    action. Note that unlike other actions, this one does not cause Inferno to break the
    polling loop, so it can be matched multiple times (not a loop) but does not change
    next step details (see the details on [finding the next step](#how-to-look-for-the-next-step)
    below).

The specifics of `start_run`, `http_get`, and `command` actions may depend on dynamic session details.
The following template tokens are allowed in fields of these actions which will be replaced
with session-specific values at execution time. For most, there is both a named version for
scripts with multiple sessions and a raw version for those with only a single session:
- **Session Id**: `{session_id}` (`{<session name>.session_id}` when multiple sessions)
- **Result Message** (from waiting tests only): `{result_message}`
  (`{<session name>.result_message}` when multiple sessions)
- **Output Value** (from waiting tests only): `{wait_outputs.KEY}`
  (`{<session name>.wait_outputs.KEY}` when multiple sessions)
- **Inferno URL**: `{inferno_base_url}` (no session-specific version - always the same for all sessions).
  This is the value of the `--inferno-base-url` (`-I`) option, or the configured base URL when not provided.

Tokens are also replaced within the contents of `@` file inputs. In `start_run` input values
provided as an object or sequence, and in the contents of `.json` file inputs, tokens are assumed
to appear within JSON strings and the replaced values are JSON-escaped. If a token cannot be
resolved (e.g., a `{result_message}` token when the session is not waiting), the script ends
with an error.

Additionally, the optional `action_description:` key can be used to provide documentation
describing the action. This has no functional effect, but is echoed during script execution
for debugging purposes.

#### How to look for the next step

After taking an action, script execution returns to a polling mode where it checks the status
of a session to determine if it has reached a stable state to match against to identify the
next step. The step that was just executed can control two aspects of this process using
the following keys:
- `timeout:` *Optional* - specifies a number of seconds to wait for the next matching state.
  The default is 120 seconds, which can be changed using the `--default-poll-timeout` (`-t`)
  option. If the timeout is reached, the script ends with an error and results are not
  checked. For `http_get` steps, this is also the timeout for the request.
- `next_poll_session:` *Optional* - the name (not suite id) of the session to poll for the next
  step. Inferno only ever polls one session at a time, so in scripts with multiple sessions,
  it must be told which session to poll next. The first session configured is used to start.
  After executing a step, Inferno will either poll the session indicated in this key or the
  session polled after the previous step if none is specified.

## Scripts with Multiple Sessions

Scripts with multiple sessions involve additional complexity but are useful for scripting the execution of
Inferno suites against each other.

Considerations to keep in mind when creating script configuration files with multiple sessions:
- Include the `name:` key for each session for use as a key to refer to the session in the steps.
- The biggest change is that steps are specific to sessions and Inferno needs to know which session
  to poll next after each step. This means that steps
  - Will always declare the name of the session they match in the `session:` key.
  - Will sometimes declare the name of the next session to poll in the `next_poll_session:` key if
    different from the session of the matched step. This corresponds to steps in the manual execution
    where the tester must change over to the tab of another session's UI.
- Templates for dynamic values in executed actions (commands, http requests, and Inferno runs)
  will use the session-specific form.
- `NOOP` actions can be used to help clarify sequencing. For example, if two
  sessions both have long running tests that interact but complete in a particular
  order due to wait interactions and don't require any external interactions. You
  could poll the session that will end last and look only for the `done` state,
  which would require `WAIT` actions on any `waiting` states so that Inferno
  recognizes them, or you could define states for each `waiting` state with `NOOP`
  actions to make clear how the active execution passes back and forth.

## Defining, Executing, and Securing Complex Commands

The `command` action option allows execution of arbitrary logic as a part of running a script.
The executed command can be anything from a simple script to a complex scripted interaction
with the tested system, for example visiting and manipulating the UI of the Inferno FHIR
Reference Server using Selenium. When all that is needed is a GET request, such as to trigger
the end of an Inferno wait dialog, use an `http_get` action instead. The following
are important considerations when using this feature:
- The executed logic must be available to the local Inferno instance. If distributed with a test
  kit for use in CI/CD pipelines, this will mean including external scripts in the test kit. For
  additional gems required only for scripts, it is recommended to add the additional gems either
  - As a development dependency in the gemspec, or 
  - Within the `:test` and `:development` sections of the Gemfile and handle `LoadError` exception
    explicitly to warn users that use the script that they need to add additional gem dependencies.
- Scripts that use `command` actions must be executed with the `--allow-commands` option of the
  `execute_script` CLI enabled. This guard forces users to opt in to arbitrary commands. When
  running multiple scripts using a wildcard pattern (or no pattern), scripts whose filename
  contains `_with_commands` are run with this option automatically.
- Be careful executing scripts that have commands which you have not reviewed.

## Example Scripts

The following Test Kits include scripts that can be executed. To execute any of them
1. Checkout the repository locally and set it up to be run in developer mode
2. Either
   - Run all the defined scripts under the local `execution_scripts` directory by executing
     `bundle exec inferno execute_script`, or
   - Locate a single target script configuration file under the `execution_scripts` directory
      and run `bundle exec inferno execute_script execution_scripts/path/to/script_config_file.yaml`
      pointing to the desired configuration file.

- [**Inferno Template**](https://github.com/inferno-framework/inferno-template): 
  New Inferno Test Kits created from the [inferno-template repository](https://github.com/inferno-framework/inferno-template)
  or the [`inferno new` CLI command](/docs/getting-started/inferno-cli.html#creating-a-new-test-kit)
  include a [simple execution configuration file](https://github.com/inferno-framework/inferno-template/blob/main/execution_scripts/inferno_template_script.yaml)
  for the example test suite included in the template.
- [**Inferno Core**](https://github.com/inferno-framework/inferno-core): Inferno Core contains
  [execution scripts](https://github.com/inferno-framework/inferno-core/tree/main/execution_scripts)
  for [sample development suites](https://github.com/inferno-framework/inferno-core/tree/main/dev_suites)
  that demonstrate features of Inferno and the `execute_script` CLI.
- [**SMART App Launch**](https://github.com/inferno-framework/smart-app-launch-test-kit):
  The SMART App Launch test kit includes both client and server tests and includes [execution scripts](https://github.com/inferno-framework/smart-app-launch-test-kit/tree/main/execution_scripts)
  demonstrating how multi-session scripts can be used to execute these tests against each other.
- [**US Core**](https://github.com/inferno-framework/us-core-test-kit):
  The US Core test kit includes [execution scripts](https://github.com/inferno-framework/us-core-test-kit/tree/main/execution_scripts)
  for both the complete server test and for just the API tests for each version of US Core.
- [**(g)(10) Certification**](https://github.com/onc-healthit/onc-certification-g10-test-kit):
  The (g)(10) Certification test kit (and [US Core test kit](https://github.com/inferno-framework/us-core-test-kit/tree/main/execution_scripts)) 
  contains [scripts](https://github.com/onc-healthit/onc-certification-g10-test-kit/tree/main/execution_scripts)
  that demonstrate one approach to scripting external interactions with tested systems, in this
  case the Inferno Reference Server.
