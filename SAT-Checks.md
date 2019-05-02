### Ideas for sat checks

Logging:
- [ ] Geen toString in error messages (or any place when not needed)
- [ ] Geen log to error
- [ ] missing placeholders in log messages
- [ ] Geen catch Exception als Exception niet gethrowed wordt.
- [ ] Geen concatenation in log messages
- [ ] Log ook exceptie variable
- [ ] Logger final

Other:
- [ ] fields die final kunnen zijn final maken.
- [ ] field sort order
- [ ] Gebruik van `StandardCharsets` ipv literal: https://github.com/checkstyle/checkstyle/pull/5191/files
- [ ] Method throws exceptie maar die wordt niet gethrowed. 
- [ ] Try with close voor streams.
- [ ] Gebruik interface ipv class (List ipv ArrayList)
- [ ] Gebruik java8 lambda voor functies
- [ ] Nog andere java8 notatie optimalisaties
- [ ] http://checkstyle.sourceforge.net/config_imports.html#RedundantImport
- [ ] http://checkstyle.sourceforge.net/config_misc.html#NewlineAtEndOfFile
- [ ] http://checkstyle.sourceforge.net/config_naming.html#StaticVariableName
- [ ] 

openHAB specific:
- [ ] Check of binding aanwezig is in: CODEOWNERS, bom and feature file
- [ ] Check if all words in label start with uppercase character
- [ ] Geen NoneNull annotation
- [ ] Null annotaties op fields en methods inline op zelfde regel.

### Automatically report sat issues to pr

https://github.com/tomasbjerre/violation-comments-to-github-maven-plugin