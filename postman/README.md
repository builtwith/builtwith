# Maintaining the BuiltWith Postman workspace

The public workspace uses the collections and specifications in this directory. Make edits here so they survive the next sync. If you edited a collection in Postman, bring that change back into the repository.

## Check a change

Run these commands from the repository root.

```sh
python -m pip install -r postman/requirements.txt
python -m unittest discover -s postman/tests
python postman/scripts/manage.py check --online
```

The checks cover request URLs, schemas, examples, credential placeholders, and changes to the public API and payment specifications. They use no BuiltWith API credits. Keep personal keys in local Postman variables.

When an endpoint or C# response model changes, update the collection and the matching declarations in `postman/contracts/`. Run `python postman/scripts/refine_spec.py`, then run the checks above and commit the generated specification with your edits. Client release workflows use the same contracts before npm staging and in Python and C# CI.

## Publish to Postman

Changes to the definitions on `main` trigger [Validate and sync Postman](https://github.com/builtwith/builtwith/actions/workflows/postman.yml). The workflow also runs weekly and can be started manually from the Actions page.

The sync uses the repository's `POSTMAN_API_KEY` secret and the IDs in `postman/manifest.json`. It updates changed resources in place and reads them back to verify the published content. Pull requests run validation only.
