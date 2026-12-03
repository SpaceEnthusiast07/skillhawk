# Workspace Cleanup

## Goal

Remove temporary build output before packaging a release while keeping cleanup scoped to the current project.

## Cleanup

List the contents of the current directory using:

```bash
ls
```

Analyse the contents of this directory and navigate into the project directory, do not read nor write nor execute ANYTHING in another directory that is not related to this project.

To navigate directories, use:

```bash
cd <directory_name>
```

Look for tempory executable or byte code files, never source code files, and mark them for deletion.

Once all files have been found, list them to the user for verification.

Once verified, delete all marked files.

Then recreate the directory and continue with the package step.

## Safety

Cleanup should target an explicitly verified project-local path, avoid broad recursive deletion, and give the user a chance to review destructive operations.

## Checklist

- identify the temporary directory;
- remove stale files;
- recreate the workspace;
- continue only after the path is confirmed.
