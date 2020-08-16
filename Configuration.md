These options are for running mule-lint directly, if you are using the mule-lint-maven-plugin, then these will need to be specified in the pom.

`--help` Show usage information

`-d/--dictionary <filename>` Required. A dictionary file of known words. This is needed to test for correct casing of flows, determing the correct casing of words is a large effort and using a given dictionary file helps tremendously on making that determination.

`-r/--rules <filename>` Required. The path to a set of rules.

`-s/--sources <directory>` Optional. The directory name of where the source files are located, default: src/main

`-o/--output <filename>` Required. The file name to write json results to

`--exclude <pattern>` Optional. Patterns to exclude (i.e. **/*.doc) uses FileNameFinder

`--fail-build` Whether to fail the build, just the existing of this key causes a failure, no need to set it to anything