## Lineage Disclaimer

The lineage parser for the qsgc does not currently parse the following Qlik load script statements:
```
// - ALIAS
// - DIRECTORY
// - EXECUTE
// - FLUSHLOG
// - FORCE
// - LOOSEN
// - MAP
// - NULLASNULL
// - NULLASVALUE
// - REM
// - SQLCOLUMNS
// - SQLTABLES
// - SQLTYPES
// - UNMAP
// - UNTAG
// - SWITCH 
```

The main purpose of the lineage parsing is to obtain data sources used to load data from outside of Qlik.  Currently, there are no plans to update lineage parsing to include the statements mentioned above.

If you require one of these statements added to lineage parsing, please open an **[issue](https://github.com/eapowertools/qs-governance-collector/issues)** and make the case for why it's needed, or better yet, read our statement on **[contributing](https://github.com/eapowertools/qs-governance-collector/blob/master/CONTRIBUTING.md)** to this project, fork the project, update, and make a pull request.