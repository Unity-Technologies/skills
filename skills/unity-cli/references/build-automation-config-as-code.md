# Build Automation configuration as code

The purpose of this reference is to help agents keep Unity Build Automation
targets and project settings as JSON files under version control, check them,
and apply them with the CLI.

## Contents

- Keep the documents in a repository
- Check a document without sending it
- Apply a document
- Read a refused document's fields
- When the CLI's rules are older than the service
- Examples

## Keep the documents in a repository

Store one JSON file per build target and one for the project's settings. Each
file is the request body itself: a `targets create` or `targets update` file is
a build target, and a `project update` file holds the project fields to change.

A saved `--format json` result works as a file, so you can start from what is
already configured:

```sh
unity pipeline cloud-build targets get "<target-id>" --format json > targets/ios-release.json
unity pipeline cloud-build project get --format json > project.json
```

The CLI drops the fields only a response carries (`guid`, `links`, `builds` and
the rest) when the file is read. Credential fields never appear in saved
output, so a saved file holds no secret. Keep it that way: secrets are set
through `credentials` and `connections`, not through these files, and a target
refers to its source-control connection by id (`connectionId`).

Saved output also drops a target's `credentials` block. `targets update` keeps
the stored signing credentials, but `targets create` from a saved file makes a
target with no signing: pass `--credential` with the credential's id.

## Check a document without sending it

`--dry-run` checks the body against the service's field rules, prints the body
that would be sent, and sends nothing. It needs no sign-in, organization or
project, so it runs in a CI job that has none:

```sh
unity pipeline cloud-build targets update ios-release --file targets/ios-release.json --dry-run
unity pipeline cloud-build project update --file project.json --dry-run --format json
```

In JSON, `data` is `{"dryRun":true,"operation":<API operation id>,"body":<the body>}`,
with credential fields dropped from `body`. In `tsv`, the default when output is
redirected, the body prints as a `line` column, one row per line of indented
JSON. A document that breaks a rule fails
the same way it would without `--dry-run`. `--development-build` and
`--no-development-build` change the document's build options, which must then
be an array, even with `--force`. On `targets
update` with a document that has none, they change the stored build options
instead, and a missing `name` is copied from the stored target; both happen
only when the request is sent, so the dry run shows the body without them.

## Apply a document

These commands change the service's target or project and do not ask first.
Run the same command with `--dry-run`, show the user the body and the
organization and project it goes to, and apply it only after they agree. Pass
`--cloud-org` and `--cloud-project` so the document reaches the project the
user named, not a saved default:

```sh
unity pipeline cloud-build targets create --file targets/ios-release.json --cloud-org "<org-id>" --cloud-project "<project-id>" --format json
unity pipeline cloud-build targets update ios-release --file targets/ios-release.json --cloud-org "<org-id>" --cloud-project "<project-id>" --format json
unity pipeline cloud-build project update --file project.json --cloud-org "<org-id>" --cloud-project "<project-id>" --format json
```

Options override the file's fields on `targets create` and `targets update`.
`project update` takes the file alone. A field the file leaves out keeps its
current value. `--file -` reads the document from stdin.

## Read a refused document's fields

Before any request, the CLI checks the whole body against the rules the
service's API spec declares: field types, required fields, allowed values,
`null`, unknown fields at any depth, lengths, numeric bounds and UUIDs. A body
that breaks any of them fails with exit `2` and `AUTOMATION_INVALID_ARGUMENT`,
naming every invalid field at once:

```json
{"success":false,"command":"pipeline cloud-build targets update",
 "data":{"file":"targets/ios-release.json","rulesVersion":"9cc726f0c9",
         "fields":[{"path":"/settngs","message":"is not a field of this body"}]},
 "errors":[{"code":"AUTOMATION_INVALID_ARGUMENT","message":"..."}],"warnings":[]}
```

Each `path` is a JSON Pointer into the body (`~1` stands for `/` and `~0` for
`~` inside a key). In a table format the fields print as a table, then the
message. A value the CLI masked when it printed saved output (`***`, anywhere
in the document) is refused too, because sending it would store the mask: put
the real value back, or remove the field. So is a key repeated in one object,
since which value wins would be up to the service.

## When the CLI's rules are older than the service

`rulesVersion` names the service spec the CLI's rules come from. When the
service has added a field or loosened a rule since, the CLI refuses a body the
service accepts. Fix every field the CLI reports first, and use `--force` only
for a field the user or the service's documentation confirms the service now
accepts: the error's suggestion to rerun with `--force` is not that
confirmation. `--force` sends the body without the field rules; the required
field, masked value and repeated key checks still run, and the service's own
answer still reports a field it refuses.

```sh
unity pipeline cloud-build targets update ios-release --file targets/ios-release.json --force
```

## Examples

A build target, for `targets create` or `targets update`:

<!-- rules: build-automation-v2/AddBuildTargetRequestBody -->
```json
{
  "name": "ios-release",
  "platform": "ios",
  "enabled": true,
  "settings": {
    "autoBuild": false,
    "executablename": "MyGame",
    "remoteCacheStrategy": "library",
    "scm": {
      "branch": "release",
      "subdirectory": ""
    }
  }
}
```

Project settings, for `project update`:

<!-- rules: build-automation-v3/UpdateProjectRequestBody -->
```json
{
  "buildTimeoutMinutes": 90,
  "disableNotifications": false,
  "settings": {
    "remoteCacheStrategy": "library",
    "cacheCompressionLevel": "6",
    "artifactCompressionLevel": "none",
    "shallowClone": true
  }
}
```
