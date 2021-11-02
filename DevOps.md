Here we document errors (and solutions) with the DevOps tooling. Each will be documented in the following format:

```
# Concise, primary error message (e.g. "Permission Denied")

## Error

Copy-and-pasted full error message in a code block (three ticks open, three ticks close)

## Reproduction

Description of the commands given and/or steps taken to reproduce the error

## Solution

Description and step-by-step instructions for the solution. If a commit has been made and merged to the primary branch, also link to the commit.
```

# Couldn't find an integrity file

## Error

When starting the container using docker compose on Windows or Linux, we get the error:

```
codewitus-web-1  | error Couldn't find an integrity file
codewitus-web-1  | error Found 1 errors.
```

## Solution

We have a workaround by running `tabularasa.sh` which deletes the `yarn.lock` file.