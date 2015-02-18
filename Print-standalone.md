[The documentation](http://mapfish.github.io/mapfish-print-doc/)

[Get the jar](https://oss.sonatype.org/content/repositories/snapshots//org/mapfish/print/print-lib/3.2-SNAPSHOT/print-lib-3.2-SNAPSHOT.jar)

[Get Jasper Studio](http://community.jaspersoft.com/project/jaspersoft-studio)

[Startup Guide](http://mapfish.github.io/mapfish-print-doc/#/jasperReports)

[Get on example (`config.yaml`, `requestData.json` and `*.jrxml`)](https://github.com/mapfish/mapfish-print/tree/development/examples/src/test/resources/examples), i.e.: [verboseExample](https://github.com/mapfish/mapfish-print/tree/development/examples/src/test/resources/examples/verboseExample)

Tree important parts in the `config.yaml`:
- The attributes: describe what we should give the the print.
- The processors: describe what the mapfish print should do.
- The reportTemplate: the report used with Jasper Report to do the final print.

Run it standalone:
`java -jar print-lib-3.2-SNAPSHOT.jar -verbose 2 -config config.yaml -spec requestData.json -output output.pdf`