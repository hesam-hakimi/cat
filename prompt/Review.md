Hi, thanks for explaining your solution, it helps.

1. The binding

My opinion: we don't wait for this, and saving dbo is not wrong.

The Registry is the only place where the app finds the schema and table of a dataset. The SQL and the access check (ASKTD-97) read them from there. So the identifier is not the name of the table in the source. It is the place where the table sits in the environment where the app runs. In the dev sandbox the table sits under dbo, so this Registry must say dbo. If it says the schema from the file, it points to a table that does not exist here, and a query on it fails.

The binding is needed exactly because the two schemas are different. If they were the same, we would not need it. The Story describes your case: the export carries the schema of the source, and in the dev sandbox the same tables sit under another schema.

So please build it like this:
- A small binding for each environment: for each table, the schema where it sits there. For the dev sandbox that is three rows, all dbo.
- The import takes the schema from the binding for both steps: the check of the physical table, and the saved identifier. Then both describe the same object.
- A table with no binding: the import stops, in the dry run and in the applied run, and writes nothing.
- The setting with one schema must not fill in for a missing binding.
- The schema from the file is not lost: keep it as information, separate from the identifier.

Before you build, please send me a few lines: where the binding lives, how a person fills it for an environment, and where you keep the schema from the file.

The "Missing in database" tab is good, please keep it.

2. Recipe builders

Yes, please match main and bring the builders back. This Story must not change Recipes or builders. Which builders a new Recipe can use is decided in ASKTD-83 and ASKTD-84.

Thanks!
